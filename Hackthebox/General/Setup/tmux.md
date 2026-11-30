## 0. Khái niệm

|Thuật ngữ|Ý nghĩa|Ví dụ|
|---|---|---|
|**Session**|Một phiên làm việc, sống độc lập với cửa sổ terminal|`htb-box1`, `ctf`|
|**Window**|"Tab" trong session|`vpn`, `recon`, `shell`|
|**Pane**|Ô chia nhỏ trong một window|listener ở trái, scan ở phải|

Điểm mạnh nhất: **detach / attach**. Đóng terminal hoặc rớt SSH thì session vẫn chạy, vào lại là thấy nguyên trạng.

---

## 1. Session (gõ ở shell)

```bash
tmux                        # tạo session mới (tên 0, 1, 2...)
tmux new -s htb             # tạo session tên htb
tmux new -As main           # vào session main, nếu chưa có thì tạo mới
tmux ls                     # liệt kê session
tmux attach -t htb          # vào lại session htb  (rút gọn: tmux a -t htb)
tmux kill-session -t htb    # xóa session
tmux kill-server            # tắt hết mọi thứ
```

SSH từ Mac vào Parrot và vào luôn tmux:

```bash
ssh parrot -t "tmux new -As main"
```

Trong tmux:

|Phím|Tác dụng|
|---|---|
|`Prefix d`|**Detach** (thoát ra, session vẫn chạy)|
|`Prefix s`|Danh sách session, chọn bằng mũi tên + Enter|
|`Prefix $`|Đổi tên session|
|`Prefix (` / `Prefix )`|Chuyển session trước / sau|

---

## 2. Window (tab)

|Phím|Tác dụng|
|---|---|
|`Prefix c`|Window mới (giữ nguyên thư mục hiện tại)|
|`Prefix ,`|Đổi tên window (ví dụ `recon`)|
|`Prefix 1` ... `9`|Nhảy tới window số 1-9|
|`Prefix n` / `Prefix p`|Window kế tiếp / trước đó|
|`Prefix Ctrl+h` / `Prefix Ctrl+l`|Window trước / sau (giữ Ctrl bấm liên tiếp được)|
|`Prefix Tab`|Quay lại window vừa dùng trước đó|
|`Prefix w`|Danh sách window, chọn bằng mũi tên|
|`Prefix &`|Đóng window (hỏi xác nhận)|

Số window tự đánh lại khi đóng bớt (`renumber-windows on`).

---

## 3. Pane (chia ô)

|Phím|Tác dụng|
|---|---|
|`Prefix \|` hoặc `Prefix \`|Chia **trái / phải** (`\` không cần Shift)|
|`Prefix -`|Chia **trên / dưới**|
|`Prefix h` `j` `k` `l`|Chuyển sang pane trái / dưới / trên / phải|
|`Prefix H` `J` `K` `L`|Kéo giãn pane 5 ô (giữ Prefix, bấm liên tiếp được)|
|`Prefix z`|**Zoom** pane toàn màn hình, bấm lại để thu nhỏ|
|`Prefix x`|Đóng pane (hỏi xác nhận, bấm `y`)|
|`Prefix !`|Tách pane ra thành window riêng|
|`Prefix {` / `Prefix }`|Đổi chỗ pane với pane trước / sau|
|`Prefix Space`|Xoay qua các kiểu bố cục có sẵn|
|`Prefix q`|Hiện số pane (bấm số để nhảy tới)|

Pane mới luôn mở đúng thư mục bạn đang đứng, nên `cd ~/htb/box` rồi chia ra là các pane đều ở đó.

**Chuột:** bấm vào pane để chọn, kéo đường viền để đổi kích thước, lăn chuột để cuộn lịch sử, bấm vào tên window ở thanh dưới để chuyển.

---

## 4. Cuộn và copy (vi mode)

Vào copy mode: `Prefix [` (hoặc lăn chuột lên). Thoát: `q`.

|Phím (trong copy mode)|Tác dụng|
|---|---|
|`h` `j` `k` `l`|Di chuyển|
|`Ctrl+u` / `Ctrl+d`|Lên / xuống nửa trang|
|`g` / `G`|Lên đầu / xuống cuối lịch sử|
|`/` rồi gõ chữ|Tìm xuôi, `n` kế tiếp, `N` ngược lại|
|`?` rồi gõ chữ|Tìm ngược|
|`v`|Bắt đầu chọn|
|`Ctrl+v`|Chọn dạng khối chữ nhật|
|`y`|**Copy vào clipboard hệ thống** (cần `xclip`) rồi thoát|

- **Kéo chuột** chọn chữ cũng tự copy vào clipboard khi thả chuột.
- **Dán trong tmux:** `Prefix ]`. Dán trong terminal thường: `Ctrl+Shift+V`.
- **Muốn bôi đen kiểu terminal thường** (bỏ qua tmux): giữ `Shift` khi kéo chuột (trên Terminal/iTerm2 của Mac thì giữ `Option`).
- Chưa cài xclip: `sudo apt install xclip`.

---

## 5. Ghi log (cho ghi chú / báo cáo)

|Phím|Tác dụng|
|---|---|
|`Prefix P` (Shift+p)|**Bật / tắt** ghi log pane hiện tại (ghi nối tiếp)|
|`Prefix S` (Shift+s)|Lưu **toàn bộ scrollback** của pane ra file (ghi đè lần trước)|

File nằm ở `~/tmux_logs/`:

```bash
ls ~/tmux_logs
less -R ~/tmux_logs/htb-1.2.log                     # đọc log đúng màu (tên file theo session-window.pane)
grep -i "password" ~/tmux_logs/scrollback-*.txt     # tìm nhanh trong log
```

Log pane là dòng chảy liên tục kể từ lúc bật, scrollback là ảnh chụp tại thời điểm bấm. Mẹo: bật log (`Prefix P`) ở pane làm việc ngay khi bắt đầu một box.

---

## 6. Thanh trạng thái

```
[ tên session ]  1:bash  2:recon  3:shell          PREFIX  VPN: 10.10.14.5/23 | 23:46
```

- Cửa sổ đang chọn được tô nền xanh.
- `PREFIX` hiện (đảo màu) khi bạn vừa bấm `Ctrl+a`, tức tmux đang chờ phím tiếp theo.
- `VPN: ...` là IP của `tun0` (cập nhật mỗi 5 giây), hoặc `down` khi chưa nối VPN. Tiện để lấy IP cho reverse shell.

---

## 7. Cấu hình và plugin

|Phím|Tác dụng|
|---|---|
|`Prefix r`|Nạp lại `~/.tmux.conf`|
|`Prefix I` (Shift+i)|**Cài** plugin (TPM)|
|`Prefix U` (Shift+u)|Cập nhật plugin|
|`Prefix Alt+u`|Gỡ plugin đã xóa khỏi config|
|`Prefix Ctrl+s`|Lưu session (resurrect)|
|`Prefix Ctrl+r`|Khôi phục session đã lưu|

- **tmux-continuum** tự lưu session mỗi 15 phút và tự khôi phục khi bật lại tmux sau khi reboot VM.
- Cài TPM lần đầu: `git clone https://github.com/tmux-plugins/tpm ~/.tmux/plugins/tpm`, rồi vào tmux bấm `Prefix I`.

---

## 8. Phím mặc định hay dùng khác

|Phím|Tác dụng|
|---|---|
|`Prefix ?`|Xem toàn bộ phím tắt đang có|
|`Prefix :`|Gõ lệnh tmux (ví dụ `kill-pane`)|
|`Prefix t`|Hiện đồng hồ|
|`Prefix Ctrl+a`|Gửi `Ctrl+a` thật vào chương trình (ví dụ về đầu dòng trong shell)|

---

## 9. Quy trình gợi ý khi làm một box HTB

```bash
mkbox boxname                 # (hàm tự tạo ~/htb/boxname/{nmap,loot,exploits})
tmux new -As boxname
```

|Window|Dùng cho|
|---|---|
|`1:vpn`|`sudo openvpn file.ovpn`, để chạy nền, nhìn IP ở thanh dưới|
|`2:recon`|nmap, ffuf, gobuster|
|`3:shell`|pane trái: listener `nc -lvnp 4444`; pane phải: exploit|
|`4:notes`|`vim notes.md` hoặc `nano notes.md`|

Trước khi bắt đầu: `Prefix P` ở window recon và shell để log lại.

---

## 10. Phím mở rộng đáng thêm (từ file mẫu của tmux)

File mẫu `/usr/share/doc/tmux/example_tmux.conf` có hai phím rất hữu ích khi làm pentest. Chúng **chưa có** trong config hiện tại, muốn dùng thì thêm vào `~/.tmux.conf` rồi `Prefix r`:

```tmux
# Prefix y : gõ một lệnh vào tất cả pane cùng lúc (bật / tắt)
bind y setw synchronize-panes \; display-message "synchronize-panes #{?synchronize-panes,on,off}"

# Prefix m : báo khi pane đó có output mới (tiện khi chờ scan xong)
bind m setw monitor-activity \; display-message "monitor-activity #{?monitor-activity,on,off}"
```

Lưu ý với file mẫu: **không copy nguyên file đó làm `~/.tmux.conf`**. Nó tự mở các window `irssi`, `emacs`, `mutt` (máy bạn có thể không cài), đổi thanh trạng thái sang màu đỏ, giữ lại pane đã thoát (`remain-on-exit`), và thiếu các phần đang dùng (logging, copy xclip, VPN, plugin). Chỉ nên lấy những dòng bạn thích.

---

## 11. Gỡ lỗi nhanh

|Hiện tượng|Cách xử lý|
|---|---|
|`Ctrl+a` không có tác dụng|Bấm prefix, **thả**, rồi mới bấm phím sau. Kiểm tra Fusion có chặn phím Control không|
|`y` không copy ra ngoài|`which xclip`, chưa có thì `sudo apt install xclip`|
|Thanh dưới không hiện `VPN:`|`Prefix r` để nạp lại config, xem tmux báo lỗi ở dòng nào|
|`Prefix I` không tải plugin|Kiểm tra `ls ~/.tmux/plugins/tpm`, chưa có thì clone TPM|
|Đang SSH vào máy khác cũng chạy tmux (lồng nhau)|Bấm `Prefix` **hai lần** (`Ctrl+a Ctrl+a`) để gửi phím vào tmux bên trong|
|Muốn thoát hết|`Prefix d` để detach, hoặc `tmux kill-server` để tắt cả server|