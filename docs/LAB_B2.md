# Lab B2: Đọc BL31 bằng GDB: đường đi của SMC và PSCI `CPU_ON`

## Mở đầu: B2 là gì

Ở A4 bạn đã tự viết một "BL31 mini": `el3_smc_handler()` nhận `smc`, dùng `switch` để chọn việc, sửa `trap_frame`, rồi `eret` về. Ở B1 bạn thấy BL31 thật chạy, nhưng chỉ nhìn từ bên ngoài (log, `SCR_EL3` ở đầu mỗi tầng).

B2 mở BL31 ra xem bên trong, bằng GDB, trên stack đang chạy. Ta theo dõi **một lệnh gọi cụ thể**: lúc Linux bật CPU thứ hai bằng PSCI `CPU_ON`. Lệnh này rất đáng xem vì nó đi qua gần như mọi thứ quan trọng của BL31:

```
CPU 0, Linux     smc CPU_ON(target=1, entry=...)
CPU 0, BL31      vector → tra bảng service → PSCI → báo OP-TEE → "đánh thức" CPU 1
CPU 1, BL1/BL31  đang ngủ từ lúc reset → thức dậy → warm boot vào BL31
CPU 1, BL31      khởi tạo OP-TEE trên CPU 1 → eret vào Linux ở đúng địa chỉ entry
```

So với Part A:

| Part A (bạn tự viết) | BL31 thật (B2) |
|---|---|
| `include/vector_table.h`: lưu `trap_frame` trên stack | `bl31/aarch64/runtime_exceptions.S`: lưu vào `cpu_context_t` |
| `el3_smc_handler()`: một `switch` | bảng **runtime service**, tra theo các bit của function ID |
| `trap_frame` (31 thanh ghi + ELR + SPSR) | `cpu_context_t`: **một bộ cho mỗi world, mỗi CPU** |
| `payload_done()`: xoá thanh ghi, bật NS, `eret` | `opteed` + `cm_*`: lưu/khôi phục context của từng world |
| `start.S`: core khác 0 thì `wfe` mãi mãi | core khác 0 ngủ trong **hold pen**, được đánh thức bằng PSCI `CPU_ON` |

Theo README, B2 xong khi có hai thứ:
1. **Một script GDB tự động theo dõi đường đi `CPU_ON`** (`bsp/scripts/b2.gdb`) và một test chạy nó (`make -C bsp trace` → `B2: PASS`).
2. **Đường đi của SMC được ghi lại** trong `docs/NOTES.md`, mục B2.

Thời gian ước tính: 4 – 6 giờ. Như các lab trước, mỗi bước có **Làm**, **Kiểm tra** và **Câu hỏi**. Đáp án ghi vào `docs/NOTES.md`, mục `B2: lab answers` (bạn tự tạo).

**Về code trong lab.** Bước 1–4 chỉ dùng GDB bằng tay, không viết code. Bước 5 bạn viết script GDB: phần khung được điền sẵn, những chỗ mang khái niệm được để lại dưới dạng `TODO(B2-x)`. Script test và target `make` được cho đầy đủ.

**Điều kiện tiên quyết**
- Lab B1 xong, đặc biệt **bước 6** (GDB qua từng tầng boot).
- Stack đã build: `./bsp/dock make -C bsp test` → `B1: PASS`.

**Quy ước** (giống lab B1)
- `$` là lệnh trên host, chạy từ thư mục gốc của repo.
- Mọi bước dùng GDB đều cần **hai terminal**:
  - Terminal 1: `./bsp/dock make -C bsp debug` (QEMU dừng ở lệnh đầu tiên, chờ GDB ở port 1234).
  - Terminal 2: `gdb-multiarch -q -x bsp/out/lab/b2.gdbinit` (file tạo ở bước 1).
  - Xong một lần thử: trong GDB gõ `kill` rồi `quit`. Muốn thử lại thì chạy lại `make -C bsp debug` ở terminal 1.
- Với QEMU, **mỗi CPU là một "thread" của GDB**: thread 1 = CPU 0, thread 2 = CPU 1. `info threads` liệt kê chúng, `thread 2` chuyển sang CPU 1.

**Các file sẽ tạo hoặc sửa**
```
bsp/out/lab/b2.gdbinit   file GDB dùng chung cho bước 1–4 (không đưa vào git)
bsp/scripts/b2.gdb       script theo dõi CPU_ON (bước 5, có TODO)
bsp/scripts/test_b2.sh   chạy QEMU + GDB, kiểm tra trace (bước 5, cho sẵn)
bsp/Makefile             thêm target "trace" (bước 5, cho sẵn)
docs/NOTES.md            mục B2: đường đi SMC + đáp án lab (bước 7)
```

---

## Bước 1: Một SMC đi vào BL31 như thế nào

### Đọc trước

Ở A3 bạn đã viết đường vào của exception: CPU nhảy vào ô vector → lưu thanh ghi → gọi C → khôi phục → `eret`. BL31 làm **đúng như vậy**, chỉ khác tên và nhiều bước an toàn hơn. Mở `third_party/trusted-firmware-a/bl31/aarch64/runtime_exceptions.S` và đọc theo thứ tự:

1. `vector_entry sync_exception_aarch64` (khoảng dòng 222): ô **`0x400`**, "exception từ EL thấp hơn, AArch64, Sync". Đây chính là ô mà `smc` từ payload của bạn rơi vào ở A4.
2. `.macro handle_sync_exception` (dòng 82): đọc `ESR_EL3`, lấy trường EC. Nếu là SMC thì nhảy tới `sync_handler64`. Bạn đã làm việc này trong `el3_exception_handler()`: `ESR_EC(esr) == EC_SMC64`.
3. `sync_handler64` (dòng 334 trở đi):
   - `bl prepare_el3_entry`: lưu thanh ghi của lower EL (giống `_common` lưu `x2..x30` ở A3).
   - `mov x6, sp`: `x6` trỏ vào vùng vừa lưu, tức **context**. Đây là "trap frame" của BL31.
   - Đọc `SCR_EL3.NS` và chép vào `x7` (`flags`). Nhờ vậy handler biết **ai gọi**: Secure hay Normal world.
   - Tra bảng `rt_svc_descs_indices` để tìm handler (bước 2 sẽ nói kỹ), rồi `blr x15`.
   - `b el3_exit`: khôi phục và `eret`.

### Làm

Tạo `bsp/out/lab/b2.gdbinit`:
```gdb
set pagination off
file bsp/out/tf-a/qemu/debug/bl31/bl31.elf
target remote :1234

define els
  printf "cpu=%d pc=0x%lx EL=%d SCR_EL3=0x%lx\n", $_thread, $pc, ($cpsr >> 2) & 3, $SCR_EL3
end
```
Lần này chỉ nạp symbol của BL31, vì ta chỉ quan tâm đến những gì xảy ra **sau khi boot xong**.

Terminal 1: `./bsp/dock make -C bsp debug`. Terminal 2:
```sh
$ gdb-multiarch -q -x bsp/out/lab/b2.gdbinit
(gdb) hbreak psci_smc_handler
(gdb) continue
(gdb) els
(gdb) p/x smc_fid
(gdb) p flags
(gdb) bt
(gdb) info registers ELR_EL3 SPSR_EL3
```

### Kiểm tra
```
Thread 1 hit Breakpoint 1, psci_smc_handler (smc_fid=2214592512, ..., handle=handle@entry=0xe0c8a80 <psci_ns_context>, flags=1)
cpu=1 pc=0xe0978f4 EL=3 SCR_EL3=0x63d
$1 = 0x84000000
$2 = 1
#0  psci_smc_handler (...) at lib/psci/psci_main.c:450
#1  0x000000000e098768 in std_svc_smc_handler (...) at services/std_svc/std_svc_setup.c:148
#2  0x000000000e092214 in sync_exception_handler () at bl31/aarch64/runtime_exceptions.S:452
```
`ELR_EL3` là một địa chỉ dạng `0xffff....`: địa chỉ ảo của kernel Linux, ngay sau lệnh `smc`. Các chữ số ở giữa thay đổi sau mỗi lần boot.

### Câu hỏi
1. Đọc `bt` từ dưới lên và nối với 3 bước "Đọc trước": frame nào là code assembly trong vector, frame nào là bộ chia service, frame nào là service PSCI?
2. `SCR_EL3 = 0x63d` lúc BL31 đang xử lý. Bit NS bằng mấy? Vì sao đang ở EL3 (luôn là Secure) mà `SCR_EL3.NS` vẫn bằng 1? (Gợi ý: `SCR_EL3` mô tả **lower EL**, xem A4.)
3. `flags = 1`. Tìm `is_caller_non_secure` trong `psci_main.c` (dòng 450). PSCI làm gì nếu lời gọi đến từ Secure world? Vì sao chặn như vậy là hợp lý?
4. Phía Linux, lệnh `smc` nằm trong `__arm_smccc_smc` (`third_party/linux/arch/arm64/kernel/smccc-call.S`). Đọc macro `SMCCC` trong file đó: sau lệnh `smc`, Linux lấy kết quả từ thanh ghi nào? So với `smc_call()` trong `include/smccc.h` của bạn.

---

## Bước 2: Function ID và bảng runtime service

### Đọc trước

Ở A4, `el3_smc_handler()` dùng một `switch (fid)`. BL31 không làm vậy, vì có nhiều nhóm dịch vụ do nhiều người viết: PSCI (Arm), OP-TEE, dịch vụ riêng của hãng chip (SiP)... Thay vào đó, **mỗi nhóm tự đăng ký** bằng macro `DECLARE_RT_SVC`, và BL31 chọn nhóm dựa trên các bit của function ID:

```
 31   30   29 ........ 24  23 ..... 16  15 ............ 0
┌────┬────┬──────────────┬────────────┬─────────────────┐
│Fast│ 64 │  OEN (owner) │  reserved  │ số hiệu hàm     │
└────┴────┴──────────────┴────────────┴─────────────────┘
 1 = fast (chạy xong ngay)    OEN: 0 Arm, 2 SiP, 4 Standard (PSCI), 50–63 Trusted OS
 0 = yield (có thể bị ngắt)
```
Bạn đã dùng đúng layout này trong `include/smccc.h` (`SMCCC_FAST_CALL`, `SMCCC_SMC64`, `SMCCC_OEN_SIP`).

Trong `sync_handler64`, đoạn sau ghép **OEN** và bit **Fast** thành một chỉ số, rồi tra bảng:
```asm
ubfx  x16, x0, #FUNCID_OEN_SHIFT, #FUNCID_OEN_WIDTH     // x16 = OEN
ubfx  x15, x0, #FUNCID_TYPE_SHIFT, #FUNCID_TYPE_WIDTH   // x15 = bit Fast
orr   x16, x16, x15, lsl #FUNCID_OEN_WIDTH              // chỉ số = Fast:OEN
ldrb  w15, [x14, x16]                                   // rt_svc_descs_indices[chỉ số]
tbnz  w15, 7, smc_unknown                               // không ai đăng ký → SMC_UNK
```
`DECLARE_RT_SVC` đặt mỗi descriptor vào một section riêng, nằm giữa hai nhãn `__RT_SVC_DESCS_START__` và `__RT_SVC_DESCS_END__`. Lúc khởi động, BL31 đi qua các descriptor đó và điền vào `rt_svc_descs_indices`.

### Làm
1. Tìm mọi service trong BL31 của ta:
   ```sh
   $ grep -rn "DECLARE_RT_SVC(" -A3 third_party/trusted-firmware-a/services/std_svc/std_svc_setup.c \
         third_party/trusted-firmware-a/services/arm_arch_svc/arm_arch_svc_setup.c \
         third_party/trusted-firmware-a/services/spd/opteed/opteed_main.c
   $ aarch64-linux-gnu-nm bsp/out/tf-a/qemu/debug/bl31/bl31.elf | grep RT_SVC_DESCS
   $ grep -n "RT_SVC_SIZE_LOG2" third_party/trusted-firmware-a/include/common/runtime_svc.h
   ```
2. Xem Linux gọi những SMC nào. Với `b2.gdbinit` (QEMU khởi động lại từ đầu):
   ```gdb
   (gdb) hbreak psci_smc_handler
   (gdb) commands
   > silent
   > printf "PSCI fid=0x%lx x1=0x%lx\n", $x0, $x1
   > continue
   > end
   (gdb) hbreak opteed_smc_handler
   (gdb) commands
   > silent
   > printf "OPTEED cpu=%d fid=0x%lx flags=%ld\n", $_thread, $x0, $x7
   > continue
   > end
   (gdb) continue
   ```
   Để chạy khoảng 10 giây (tới khi Linux lên `login:`), rồi `Ctrl-C` trong GDB.

### Kiểm tra
- Có 4 lời gọi `DECLARE_RT_SVC`: `arm_arch_svc`, `std_svc`, `opteed_fast`, `opteed_std`. Khoảng cách `__RT_SVC_DESCS_END__ - __RT_SVC_DESCS_START__` là `0x80`.
- Trong output có các dòng như:
  ```
  PSCI fid=0x84000000 x1=0x0
  PSCI fid=0x8400000a x1=0x80000000
  ...
  PSCI fid=0xc4000003 x1=0x1
  OPTEED cpu=2 fid=0xbe000005 flags=0
  OPTEED cpu=2 fid=0xb200000a flags=1
  OPTEED cpu=1 fid=0x32000012 flags=1
  ```

### Câu hỏi
1. Từ khoảng cách `0x80` và `RT_SVC_SIZE_LOG2`, tính số service. Có khớp với số lần gọi `DECLARE_RT_SVC` không?
2. Giải mã từng function ID dưới đây theo bảng bit ở trên (Fast? 64-bit? OEN? số hiệu?). Rồi tìm tên của nó:
   | FID | Fast | SMC64 | OEN | Số | Tên |
   |---|---|---|---|---|---|
   | `0x84000000` | | | | | |
   | `0x8400000a` | | | | | |
   | `0xc4000003` | | | | | |
   | `0xb200000a` | | | | | |
   | `0x32000012` | | | | | |
   | `0xbe000005` | | | | | |

   Gợi ý: PSCI ở `third_party/linux/include/uapi/linux/psci.h`. OP-TEE ở `third_party/optee_os/core/arch/arm/include/sm/optee_smc.h`, tìm `FUNCID_... U(n)`. `0xbe000005` ở `third_party/trusted-firmware-a/services/spd/opteed/teesmc_opteed.h`.
3. `opteed` đăng ký **hai** descriptor cho cùng dải OEN 50–63: `opteed_fast` và `opteed_std`. Vì sao cần hai? Nhìn đoạn assembly tra bảng: bit nào của FID làm chúng khác nhau?
4. `0xbe000005` có `flags = 0`: ai gọi SMC này, và nó báo điều gì cho BL31? (Đọc `TEESMC_OPTEED_RETURN_CALL_DONE` trong `teesmc_opteed.h`.)
5. Tính function ID của `SIP_ADD` trong `include/smccc.h` của bạn. Nếu Linux gửi đúng ID đó tới BL31 thật, thì `rt_svc_descs_indices[...]` tại chỉ số tương ứng có giá trị gì, và Linux nhận lại gì? So với dòng `smc unknown` ở A4. (Đây là việc bạn sẽ thay đổi ở B3.)

---

## Bước 3: Context, phiên bản thật của `trap_frame`

### Đọc trước

Ở A4 chỉ có **một** `trap_frame`, nằm trên stack EL3, sống trong thời gian một lần xử lý SMC. Khi đổi world, bạn **xoá** thanh ghi chứ không lưu lại, vì payload chạy lượt Secure xong là bỏ luôn.

BL31 thì phải giữ **cả hai world sống song song**: Linux đang chạy, OP-TEE đang chờ, và chúng thay phiên nhau dùng CPU. Vì vậy mỗi **CPU** có **hai** `cpu_context_t`, một cho Secure và một cho Non-secure. Khi rời một world, mọi thanh ghi của nó được cất vào context của world đó. Khi quay lại, chúng được nạp ra.

Struct ở `include/lib/el3_runtime/aarch64/context.h` (khoảng dòng 280):
```
cpu_context_t
├── gpregs_ctx       x0..x30, SP_EL0           ← giống trap_frame.x[]
├── el3state_ctx     SCR_EL3, SPSR_EL3, ELR_EL3 ← giống trap_frame.spsr/elr, thêm SCR
└── el1_sysregs_ctx  SCTLR_EL1, TTBR0_EL1, VBAR_EL1, ...  ← Part A không có (bạn chỉ reset)
```

### Làm
Với `b2.gdbinit`, dừng ở lời gọi `CPU_ON`:
```gdb
(gdb) hbreak psci_smc_handler if smc_fid == 0xc4000003
(gdb) continue
(gdb) p handle
(gdb) p sizeof(cpu_context_t)
(gdb) p/x ((cpu_context_t *)handle)->gpregs_ctx.ctx_regs[0]
(gdb) p/x ((cpu_context_t *)handle)->gpregs_ctx.ctx_regs[1]
(gdb) p/x ((cpu_context_t *)handle)->gpregs_ctx.ctx_regs[2]
(gdb) p/x ((cpu_context_t *)handle)->el3state_ctx.ctx_regs[3]
(gdb) p/x $ELR_EL3
(gdb) p $sp
```
Chỉ số mảng lấy từ `context.h`: `CTX_GPREG_X0 = 0x0`, mỗi thanh ghi 8 byte. Trong `el3state_ctx`: `CTX_SCR_EL3 = 0x0`, `CTX_SPSR_EL3 = 0x10`, `CTX_ELR_EL3 = 0x18`.

### Kiểm tra
```
$1 = (void *) 0xe0c8a80 <psci_ns_context>
$2 = 704
$3 = 0xc4000003
$4 = 0x1
$5 = 0x440f558c
$6 = 0xffff....          ← bằng đúng $ELR_EL3 ở dòng tiếp theo
$7 = 0xffff....
$8 = (void *) 0xe0a28a0
```

### Câu hỏi
1. `x0`, `x1`, `x2` của Linux nằm ở đâu trong context? Theo `psci.h` của Linux, ba giá trị `0xc4000003`, `0x1`, `0x440f558c` nghĩa là gì?
2. `handle` trỏ tới `psci_ns_context`. Tìm biến này trong `lib/psci/psci_setup.c` (dòng 33). `PER_CPU_DEFINE` nghĩa là gì, và vì sao context phải **mỗi CPU một bộ**? (Gợi ý: hai CPU cùng gọi SMC một lúc.)
3. `$sp = 0xe0a28a0` nhưng `handle = 0xe0c8a80`. Hai địa chỉ khác nhau. Đọc lại `sync_handler64`: lúc vào exception, `SP_EL3` trỏ vào đâu? Sau `msr spsel, #MODE_SP_EL0` thì code C chạy trên stack nào? (Nối với câu hỏi 3 bước 6 của lab B1.)
4. Ở A4, `payload_done()` sửa `tf->elr` để lần `eret` tiếp theo đi tới chỗ khác. BL31 làm việc tương tự bằng cách nào? Đọc `cm_set_next_eret_context` trong `lib/el3_runtime/aarch64/context_mgmt.c`: nó **chọn** context nào sẽ được `el3_exit` dùng?

---

## Bước 4: CPU 1 ở đâu trước khi được bật?

### Đọc trước

Ở A1, `start.S` của bạn cho các core khác 0 vào vòng `wfe` mãi mãi. TF-A làm gần giống, nhưng có **cách để đánh thức** chúng. Cách đó gọi là **hold pen** (chuồng giữ):

```
secure SRAM 0x0e000000:
  +0x00  mailbox: địa chỉ "warm entry" mà core vừa thức dậy sẽ nhảy tới
  +0x08  hold[0]: trạng thái của CPU 0   (0 = WAIT, 1 = GO)
  +0x10  hold[1]: trạng thái của CPU 1
```
- Lúc reset, CPU 1 chạy vào BL1 như CPU 0, nhưng BL1 thấy mình không phải core chính nên gọi `plat_secondary_cold_boot_setup` (`plat/qemu/common/aarch64/plat_helpers.S:64`): lặp mãi "đọc `hold[1]` → bằng 0 thì `wfe`".
- Khi BL31 khởi động, nó ghi địa chỉ `bl31_warm_entrypoint` vào mailbox (`plat_setup_psci_ops` trong `plat/qemu/common/qemu_pm.c`).
- PSCI `CPU_ON` tới hàm `qemu_pwr_domain_on` (`qemu_pm.c:124`): ghi `hold[1] = GO` rồi `sev` (đánh thức mọi core đang `wfe`).
- CPU 1 thấy GO, xoá lại về WAIT, đọc mailbox, rồi `br` tới đó.

Đây là khác biệt giữa **cold boot** (CPU 0: reset → BL1 → BL2 → BL31 → ...) và **warm boot** (CPU 1: vào thẳng BL31, vì mọi thứ đã được khởi tạo).

### Làm
```gdb
(gdb) add-symbol-file bsp/out/tf-a/qemu/debug/bl1/bl1.elf
(gdb) info threads
(gdb) hbreak qemu_pwr_domain_on
(gdb) continue
(gdb) x/3gx 0x0e000000
(gdb) info symbol *(long *)0x0e000000
(gdb) thread 2
(gdb) els
(gdb) x/3i $pc
(gdb) thread 1
(gdb) finish
(gdb) x/3gx 0x0e000000
```

### Kiểm tra
```
  Id   Target Id                    Frame
* 1    Thread 1.1 (CPU#0 [running]) 0x0000000000000000 in ?? ()
  2    Thread 1.2 (CPU#1 [running]) 0x0000000000000000 in ?? ()
...
0xe000000:	0x000000000e090180	0x0000000000000000
0xe000010:	0x0000000000000000
bl31_warm_entrypoint in section .text of .../bl31.elf
[Switching to thread 2 (Thread 1.2)]
cpu=2 pc=0x48ec EL=3 SCR_EL3=0x...
=> 0x48ec <plat_secondary_cold_boot_setup+44>:	wfe
   0x48f0 <plat_secondary_cold_boot_setup+48>:	b	0x48d0 <plat_secondary_cold_boot_setup+16>
...
Value returned is $1 = 0
0xe000000:	0x000000000e090180	0x0000000000000000
0xe000010:	0x0000000000000000
```

### Câu hỏi
1. CPU 1 đang chạy code của **BL1** (`pc = 0x48ec`, trong flash) dù BL1 đã "xong việc" từ lâu. Vì sao code đó vẫn còn chạy được?
2. Sau `finish`, `hold[1]` (ở `0xe000010`) lại bằng 0, dù `qemu_pwr_domain_on` vừa ghi GO. Ai đã xoá nó? Tìm dòng tương ứng trong `poll_mailbox`.
3. `qemu_pwr_domain_on` trả về 0 (`PSCI_E_SUCCESS`) **trước khi** CPU 1 chạy xong việc khởi động. Vậy "thành công" của `CPU_ON` nghĩa là gì? Linux làm sao biết CPU 1 đã thật sự lên? (Bước 8 sẽ kiểm chứng.)
4. So với `park:` trong `src/start.S` của Part A: muốn payload của bạn đánh thức được core 1, bạn cần thêm những gì?

---

## Bước 5: Script GDB tự động theo dõi `CPU_ON`

Bây giờ gom bước 1–4 thành một script chạy tự động, không cần gõ tay. Script đặt breakpoint ở từng chặng, mỗi breakpoint in một dòng `B2: n ...` rồi tự `continue`. Test sẽ kiểm tra các dòng đó có đủ và **đúng thứ tự** không.

Đường đi cần theo dõi (dùng cả thread 1 và thread 2):
```
B2: 1  CPU 0  Linux gọi SMC CPU_ON, tới service PSCI
B2: 2  CPU 0  PSCI báo opteed (SPD) "sắp bật CPU 1"
B2: 3  CPU 0  hook của platform QEMU: ghi hold[1] = GO, sev
B2: 4  CPU 1  thức dậy, nhảy vào warm entry của BL31
B2: 5  CPU 1  PSCI tiếp tục warm boot
B2: 6  CPU 1  PSCI báo opteed "CPU 1 đã lên" → opteed cho OP-TEE khởi tạo trên CPU 1
B2: 7  CPU 1  mỗi lần BL31 rời EL3 (eret): đi đâu, world nào
B2: 8  CPU 1  lần eret vào Normal world: xong
```

### 5a. Target `make` (cho sẵn)

Thêm vào `bsp/Makefile`, ngay sau target `test`, và thêm `trace` vào dòng `.PHONY`:
```make
# B2: trace PSCI CPU_ON through BL31 with GDB. QEMU waits for GDB on port
# 1235, so "make debug" (port 1234) can run at the same time.
trace: bin
	BIN=$(BIN) QEMU_FLAGS="$(QEMU_FLAGS)" ./scripts/test_b2.sh
```

### 5b. Script test (cho sẵn)

Tạo `bsp/scripts/test_b2.sh` rồi `chmod +x`:
```bash
#!/bin/bash
# B2: trace PSCI CPU_ON (Linux brings up CPU1) through BL31 with GDB, then
# check the trace. Run through bsp/Makefile ("make -C bsp trace"), which sets
# BIN and QEMU_FLAGS.
set -u
cd "$(dirname "$0")"
here=$PWD
root=$(cd ../.. && pwd)
: "${BIN:?run via make -C bsp trace}" "${QEMU_FLAGS:?run via make -C bsp trace}"
elf=$root/bsp/out/tf-a/qemu/debug/bl31/bl31.elf
log=$BIN/b2-trace.log

# Every exit from BL31 to a lower EL goes through the eret at the end of
# el3_exit. BL1 has a function with the same name, so take it from bl31.elf.
eret=$(aarch64-none-linux-gnu-objdump -d "$elf" |
       awk '/<el3_exit>:/ {f = 1} f && /\teret/ {print $1; exit}' | tr -d :)
[ -n "$eret" ] || { echo "B2: FAIL no eret found in el3_exit"; exit 1; }

# QEMU starts halted (-S) and waits for GDB; the script drives the whole run.
(cd "$BIN" && exec qemu-system-aarch64 $QEMU_FLAGS -gdb tcp::1235 -S \
     </dev/null >"$BIN/b2-console.log" 2>&1) &
qemu=$!
sleep 1
(cd "$root" && timeout 120 gdb-multiarch -q -batch \
     -ex "set \$eret = 0x$eret" -x "$here/b2.gdb") >"$log" 2>&1
kill $qemu 2>/dev/null
wait $qemu 2>/dev/null

grep '^B2:' "$log"
fail=0
# check REGEX: REGEX (extended) must match a line of the trace.
check() {
    if ! grep -qE -- "$1" "$log"; then
        echo "B2: FAIL missing: $1"
        fail=1
    fi
}
check '^B2: 1 CPU_ON smc fid=0xc4000003 target_mpidr=0x1 entry=0x[0-9a-f]+$'
check '^B2: 2 opteed svc_on target=0x1$'
check '^B2: 3 qemu_pwr_domain_on mpidr=0x1$'
check '^B2: 4 bl31_warm_entrypoint$'
check '^B2: 5 psci_warmboot_entrypoint cpu_idx=1$'
check '^B2: 6 opteed svc_on_finish$'
check '^B2: 7 eret ELR_EL3=0x[0-9a-f]+ SPSR_EL3=0x3c5 SCR_EL3=0x[0-9a-f]+$'
check '^B2: 8 CPU1 enters the normal world$'

# The stages must appear in this order (repeated "7" lines count once).
seq=$(sed -n 's/^B2: \([0-9]\) .*/\1/p' "$log" | uniq | tr -d '\n')
if [ "$seq" != 12345678 ]; then
    echo "B2: FAIL stages out of order: $seq"
    fail=1
fi

# CPU1 must enter Linux exactly where Linux asked in the CPU_ON call.
entry=$(sed -n 's/^B2: 1 .* entry=\(0x[0-9a-f]*\)$/\1/p' "$log")
last=$(sed -n 's/^B2: 7 eret ELR_EL3=\(0x[0-9a-f]*\) .*/\1/p' "$log" | tail -1)
if [ -z "$entry" ] || [ "$entry" != "$last" ]; then
    echo "B2: FAIL CPU1 entered the normal world at $last, Linux asked for $entry"
    fail=1
fi

if [ $fail -ne 0 ]; then
    echo "B2: trace: $log"
    exit 1
fi
echo "B2: PASS"
```

### 5c. Script GDB (bạn viết)

Tạo `bsp/scripts/b2.gdb`. Breakpoint `B2: 1` được làm mẫu đầy đủ. Bạn điền các `TODO`. Mỗi dòng `printf` phải **khớp đúng** định dạng mà `test_b2.sh` kiểm tra.

```gdb
# B2: trace PSCI CPU_ON (Linux brings up CPU1) through BL31, on both CPUs.
# Run by bsp/scripts/test_b2.sh, which sets $eret (address of the eret at the
# end of BL31's el3_exit) and starts QEMU halted, waiting on port 1235.
# Each breakpoint prints one "B2: n" line and continues by itself.
set pagination off
set confirm off
file bsp/out/tf-a/qemu/debug/bl31/bl31.elf
target remote :1235

# Which CPU (GDB thread), its exception level, and SCR_EL3.
define b2_state
  printf "     cpu=%d EL=%d SCR_EL3=0x%lx\n", $_thread, ($cpsr >> 2) & 3, $SCR_EL3
end

# 1. CPU0: Linux's SMC reaches the PSCI service. Linux makes many PSCI calls
#    while booting; the condition keeps only CPU_ON (64-bit).
#    smc_fid/x1/x2 are still in x0/x1/x2: the dispatcher passes them through.
hbreak psci_smc_handler if smc_fid == 0xc4000003
commands
  silent
  printf "B2: 1 CPU_ON smc fid=0x%lx target_mpidr=0x%lx entry=0x%lx\n", $x0, $x1, $x2
  b2_state
  continue
end

# 2. CPU0: PSCI lets the Secure Payload Dispatcher know a CPU is coming up.
# TODO(B2-1): which opteed function is registered as .svc_on? Read
#   services/spd/opteed/opteed_pm.c (the opteed_pm struct near the end) and
#   lib/psci/psci_on.c (where psci_spd_pm->svc_on is called).
#   Print: "B2: 2 opteed svc_on target=0x%lx" with the target MPIDR.

# 3. CPU0: the platform hook that releases CPU1 from the hold pen.
# TODO(B2-2): which plat_psci_ops hook does psci_cpu_on_start() call, and what
#   is QEMU's implementation called (plat/qemu/common/qemu_pm.c)?
#   Print: "B2: 3 qemu_pwr_domain_on mpidr=0x%lx"

# 4. CPU1: wakes up and jumps to the address in the mailbox.
# TODO(B2-3): break on the warm entry point of BL31 (the address you read from
#   the mailbox in step 4). It is an assembly label, not a C function: use
#   "hbreak *symbol" so GDB does not try to skip a C prologue.
#   Print: "B2: 4 bl31_warm_entrypoint"

# 5. CPU1: the generic PSCI warm boot code.
# TODO(B2-4): bl31_warm_entrypoint (bl31/aarch64/bl31_entrypoint.S) calls a
#   PSCI C function for every warm boot. Find it and break there.
#   Print: "B2: 5 psci_warmboot_entrypoint cpu_idx=%d"

# 6. CPU1: PSCI tells opteed that CPU1 is up; opteed then runs OP-TEE's
#    cpu_on entry on CPU1 before anything else runs there.
# TODO(B2-5): the opteed function registered as .svc_on_finish.
#   Print: "B2: 6 opteed svc_on_finish"

# 7/8. CPU1: every exit from BL31 to a lower EL goes through one eret.
#    "thread 2" makes the breakpoint fire only on CPU1.
hbreak *$eret thread 2
commands
  silent
  printf "B2: 7 eret ELR_EL3=0x%lx SPSR_EL3=0x%lx SCR_EL3=0x%lx\n", $ELR_EL3, $SPSR_EL3, $SCR_EL3
  # TODO(B2-6): this eret enters the normal world when one bit of SCR_EL3 is
  #   set. Test that bit; if set, print "B2: 8 CPU1 enters the normal world",
  #   then "kill" and "quit". Otherwise "continue".
  #   GDB syntax:  if (<expr>) ... else ... end
end

continue
```

Gợi ý chung:
- Breakpoint đặt ở đầu một hàm C (`hbreak tên_hàm`) dừng **sau prologue**. Lúc đó tham số vẫn còn trong `x0`, `x1`... (bản build debug của TF-A dùng `-O`, nên GDB đôi khi báo `<optimized out>` cho tên biến, nhưng thanh ghi thì luôn đọc được).
- `thread 2` sau một `hbreak` chỉ cho breakpoint dừng trên CPU 1. Ở B2: 4–6 không cần, vì chỉ CPU 1 đi qua đó.

### Làm
```sh
$ ./bsp/dock make -C bsp trace
```
Chỉ mất vài giây: script dừng ngay khi CPU 1 vào Linux, không chờ boot xong.

### Kiểm tra
```
B2: 1 CPU_ON smc fid=0xc4000003 target_mpidr=0x1 entry=0x440f558c
B2: 2 opteed svc_on target=0x1
B2: 3 qemu_pwr_domain_on mpidr=0x1
B2: 4 bl31_warm_entrypoint
B2: 5 psci_warmboot_entrypoint cpu_idx=1
B2: 6 opteed svc_on_finish
B2: 7 eret ELR_EL3=0xe1018ec SPSR_EL3=0x3c5 SCR_EL3=0xe30
B2: 7 eret ELR_EL3=0x440f558c SPSR_EL3=0x3c5 SCR_EL3=0x635
B2: 8 CPU1 enters the normal world
B2: PASS
```
Toàn bộ output của GDB (cả dòng `cpu=... EL=... SCR_EL3=...`) nằm ở `bsp/out/bin/b2-trace.log`.

**Break test** (như Part A): đổi điều kiện của B2: 1 thành `0xc4000004`, chạy lại, xem test báo gì, rồi sửa lại.

### Câu hỏi
1. Nhìn cột `cpu=` trong `b2-trace.log`: chặng nào chạy trên CPU 0, chặng nào trên CPU 1? Vì sao chặng 1–3 không thể chạy trên CPU 1?
2. Có **hai** dòng `B2: 7`. Lần thứ nhất `SCR_EL3 = 0xe30`, `ELR_EL3 = 0xe1018ec`: đó là đâu, world nào? (So với bảng địa chỉ ở `B1_KNOWLEDGE.md` mục 4.) Vì sao OP-TEE phải chạy trên CPU 1 **trước** Linux?
3. Lần thứ hai `ELR_EL3` bằng đúng `entry` ở `B2: 1`. Ai đã cất địa chỉ đó từ CPU 0, và CPU 1 lấy lại nó ở đâu? (Gợi ý: `warmboot_ep_info` trong `psci_cpu_on_start`, `lib/psci/psci_on.c`.)
4. Ở chặng 4–6, `SCR_EL3 = 0x238` (NS = 0). Vì sao lại khác `0x63d` ở chặng 1–3? (Gợi ý: CPU 1 chưa từng chạy Normal world; giá trị này giống ở `bl1_main` trong lab B1.)

---

## Bước 6: Đổi world giữa Linux và OP-TEE

### Đọc trước

Mở `third_party/trusted-firmware-a/services/spd/opteed/opteed_main.c`, hàm `opteed_smc_handler` (khoảng dòng 610 trở đi). Khi lời gọi đến từ Normal world (`is_caller_non_secure(flags)`) mà là việc của OP-TEE, opteed làm:
```c
cm_el1_sysregs_context_save(NON_SECURE);     // cất thanh ghi EL1 của Linux
...                                           // chép tham số vào context Secure
cm_el1_sysregs_context_restore(SECURE);      // nạp thanh ghi EL1 của OP-TEE
cm_set_next_eret_context(SECURE);            // lần eret tới sẽ vào OP-TEE
```
Khi OP-TEE làm xong, nó gọi `smc` với `TEESMC_OPTEED_RETURN_CALL_DONE` (`0xbe000005`), và opteed làm ngược lại (khoảng dòng 805–840).

So với `payload_done()` ở A4: bạn đã làm **cùng ba việc** (reset thanh ghi EL1, chọn chỗ `eret` tới, đổi `SCR_EL3.NS`), nhưng **không lưu gì lại**, vì payload Secure không bao giờ chạy tiếp.

### Làm
QEMU khởi động lại từ đầu, rồi:
```gdb
(gdb) hbreak opteed_smc_handler
(gdb) set $n = 0
(gdb) while $n < 10
 > continue
 > printf "cpu=%d fid=0x%lx flags=%ld SCR_EL3=0x%lx\n", $_thread, $x0, $x7, $SCR_EL3
 > set $n = $n + 1
 > end
```
`flags` là tham số thứ 8 của handler, nên nằm trong `x7` (đúng như `sync_handler64` đã chuẩn bị ở bước 1).

### Kiểm tra
Mười lần dừng đầu tiên của một lần boot (cột `cpu` là `$_thread`):
```
cpu=1 fid=0xbe000000 flags=0 SCR_EL3=0xe38
cpu=1 fid=0xbe000006 flags=0 SCR_EL3=0xe38
cpu=2 fid=0xbe000001 flags=0 SCR_EL3=0xe38
cpu=1 fid=0xbe000006 flags=0 SCR_EL3=0xe38
cpu=2 fid=0xbf00ff01 flags=1 SCR_EL3=0x63d
cpu=2 fid=0xbe000005 flags=0 SCR_EL3=0xe38
cpu=2 fid=0xb2000001 flags=1 SCR_EL3=0x63d
cpu=2 fid=0xbe000005 flags=0 SCR_EL3=0xe38
cpu=2 fid=0xbf00ff03 flags=1 SCR_EL3=0x63d
cpu=2 fid=0xbe000005 flags=0 SCR_EL3=0xe38
```
Bốn dòng đầu đều do OP-TEE gọi (`flags = 0`). Sau đó các lần dừng đi thành **cặp**: Linux gọi vào (`flags = 1`, `SCR_EL3 = 0x63d`), rồi OP-TEE trả về bằng `0xbe000005`.

### Câu hỏi
1. Tra `teesmc_opteed.h` để đặt tên cho `0xbe000000`, `0xbe000001`, `0xbe000006`. Nối mỗi cái với một sự kiện bạn đã thấy: OP-TEE khởi động xong trên CPU 0 (lab B1, chặng 4), OP-TEE khởi động xong trên CPU 1 (bước 5 của lab này), và một interrupt Secure.
2. Vì sao `SCR_EL3` khi OP-TEE gọi (`0xe38`) khác khi Linux gọi (`0x63d`)? Giải mã bit NS, FIQ, ST của hai giá trị. (Bảng bit ở `B1_KNOWLEDGE.md` mục 2.8.)
3. `cpu_context_t` có `el1_sysregs_ctx`, nhưng `sync_handler64` **không** lưu nó ở mỗi SMC: chỉ `opteed` gọi `cm_el1_sysregs_context_save` khi thật sự đổi world. Vì sao làm vậy? PSCI `CPU_ON` (không đổi world) có cần lưu không?
4. Viết lại `payload_done()` của Part A theo kiểu BL31 (chỉ mô tả, không cần code): nếu muốn payload Secure **chạy tiếp được** sau khi payload Non-secure gọi nó, bạn cần lưu những gì, ở đâu?

---

## Bước 7: Ghi lại đường đi SMC vào `docs/NOTES.md`

Đây là yêu cầu "Done when" của B2. Thêm mục `## B2: SMC path through BL31` vào `docs/NOTES.md`. Viết bằng tiếng Anh (quy ước của README), gồm:

1. **Đường đi của một SMC từ Linux tới PSCI**: từng chặng với file và dòng (vector `0x400` → `handle_sync_exception` → `sync_handler64` → `rt_svc_descs_indices` → `std_svc_smc_handler` → `psci_smc_handler` → `el3_exit`). Mỗi chặng ghi một câu: chặng đó làm gì.
2. **Đường đi `CPU_ON`** trên hai CPU, lấy từ output của `make -C bsp trace`, kèm giá trị `SCR_EL3` ở mỗi chặng.
3. **Bảng so sánh A4 ↔ BL31**: vector table, chọn handler, trap frame ↔ context, đổi world, xử lý FID không biết.
4. **Bảng FID** đã giải mã ở bước 2.
5. Mục `B2: lab answers`: đáp án mọi câu hỏi, và dự đoán của bước 8 (kể cả dự đoán sai, và vì sao sai).

Viết từ những gì bạn **đã đo** bằng GDB. Đừng chép từ tài liệu nếu chưa tự kiểm chứng.

---

## Bước 8: Thí nghiệm: không đánh thức CPU 1

**Dự đoán** (viết vào NOTES trước khi làm): nếu `qemu_pwr_domain_on` trả về "thành công" nhưng **không** ghi `hold[1] = GO`, thì:
- PSCI trả gì cho Linux?
- Linux có treo không? Nếu không treo thì nó in gì?
- `secure.log` có dòng `Secondary CPU 1 initializing` không?

**Làm**: terminal 1 `./bsp/dock make -C bsp debug`. Terminal 2:
```gdb
$ gdb-multiarch -q -x bsp/out/lab/b2.gdbinit
(gdb) thbreak *qemu_pwr_domain_on
(gdb) continue
(gdb) set var $x0 = 0
(gdb) set var $pc = $x30
(gdb) continue
```
`thbreak` là breakpoint dùng một lần. Hai lệnh `set var` giả làm `return 0` ngay ở lệnh đầu tiên của hàm: `x0` là giá trị trả về, `x30` (LR) là địa chỉ quay về. Hàm không chạy dòng nào, nên `hold[1]` không bao giờ thành GO. (Lệnh `return` có sẵn của GDB làm hỏng trạng thái của GDB với QEMU ở chỗ này, nên ta làm bằng tay.)

Chờ khoảng 20 giây, rồi xem console ở terminal 1 và `bsp/out/bin/secure.log`.

**Kiểm tra**
```
[    0.06....] smp: Bringing up secondary CPUs ...
[   11.9....] CPU1: failed to come online
[   11.9....] CPU1: failed in unknown state : 0x0
[   11.9....] smp: Brought up 1 node, 1 CPU
...
vault login:
```
`secure.log` **không có** dòng `Secondary CPU 1 initializing`.

**Câu hỏi**
1. PSCI đã trả `PSCI_E_SUCCESS`. Vậy Linux phát hiện CPU 1 hỏng bằng cách nào, và mất bao lâu? (Gợi ý: tìm `"failed to come online"` trong `third_party/linux/arch/arm64/kernel/smp.c`.)
2. Hệ thống vẫn boot tới `login:` với 1 CPU. So với thí nghiệm 8b của lab B1 (thiếu BL32 thì dừng hẳn): vì sao ở đây "chạy tiếp với ít CPU hơn" lại là hành vi hợp lý?
3. `opteed_cpu_on_handler` (`B2: 2`) **đã** chạy, nhưng `opteed_cpu_on_finish_handler` (`B2: 6`) thì không. Theo bạn, OP-TEE có biết CPU 1 tồn tại không?

---

## Khi xong

- `./bsp/dock make -C bsp trace` in `B2: PASS`, và `./bsp/dock make -C bsp test` vẫn in `B1: PASS`.
- `docs/NOTES.md` có mục B2 (bước 7) với đủ đáp án.
- `git status` chỉ có: `bsp/Makefile`, `bsp/scripts/b2.gdb`, `bsp/scripts/test_b2.sh`, `docs/NOTES.md`. (`bsp/out/` bị gitignore.)
- Bạn tự giải thích được, không nhìn tài liệu:
  1. Một `smc` từ Linux đi qua những chặng nào trong BL31, và BL31 chọn handler thế nào.
  2. Vì sao BL31 cần một context cho mỗi world, mỗi CPU, trong khi Part A chỉ cần một `trap_frame`.
  3. Cold boot khác warm boot thế nào, và hold pen hoạt động ra sao.

Đây là nền cho **B3**: bạn sẽ dùng `DECLARE_RT_SVC` để thêm một dịch vụ SiP của riêng mình vào chính bảng service mà bạn vừa đọc, và câu hỏi 5 của bước 2 sẽ có đáp án khác.
