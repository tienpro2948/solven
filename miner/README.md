
=====================================================================
 SRB 1-FILE  —  miner + relay trong 1 file
=====================================================================

TRONG NAY CO GI
  run                     script chinh (menu + hoi cau hinh + chay)
  srbminer/SRBMiner-MULTI miner goc 3.9.8 (Linux x86_64)
  bin/relay-linux-amd64   relay (server/client) cho x86_64
  bin/relay-linux-arm64   relay cho ARM64 (VPS ARM, Oracle free tier...)
  relay-src/              source Go cua relay (doc + build lai duoc)
  logs/                   log miner + relay
  srbm.conf               cau hinh da luu (tao sau lan chay dau)

---------------------------------------------------------------------
1. CHAY NGAY (may cua ban, mang nha)
---------------------------------------------------------------------
  tar -xzf srbm-1file.tar.gz
  cd srbm-1file
  ./run

  No se hoi lan luot:
    1. Pool        vd  pool.hashvault.pro:3333
    2. Vi          wallet cua ban
    3. Thuat toan  chon 1-9
    4. Worker      ten may
    5. So CPU      so thread
    6. Kieu chay   chon 1 = truc tiep

  Lan sau chi can:  ./run start

  Chay nen:
    ./run service        -> in ra file systemd mau, copy vao
                            /etc/systemd/system/ roi systemctl enable --now

---------------------------------------------------------------------
2. DI QUA RELAY (may bi soi traffic)
---------------------------------------------------------------------
Mo hinh:

  [miner] -> 127.0.0.1:PORT -> [relay client] ==TLS 443==> [relay server VPS] -> [pool]

  - Miner chi thay 127.0.0.1, khong bao gio thay IP pool.
  - Ra ngoai chi la 1 ket noi HTTPS binh thuong toi domain cua ban.
  - Handshake dung fingerprint Chrome (GREASE, ECH, ALPS, 16 cipher chuan).
  - Moi frame duoc dem padding ngau nhien + jitter nen kich thuoc ban ghi
    gan nhu co dinh, khong lo nhip "submit share".

BUOC 1 — tren VPS:
  a) Tro A record:  relay.tencuaban.com -> IP VPS
  b) Lay cert that:
       apt install -y certbot
       certbot certonly --standalone -d relay.tencuaban.com
     (port 80 phai trong luc lay cert)
  c) Chay:
       ./run server
       -> pool dich : pool.hashvault.pro:3333
       -> port      : 443
       -> cert      : /etc/letsencrypt/live/relay.tencuaban.com/fullchain.pem
       -> key       : /etc/letsencrypt/live/relay.tencuaban.com/privkey.pem
       -> pool dung TLS? 1 neu pool o port 443/4443, 0 neu 3333

     Chay nen: ./run service  roi copy unit vao /etc/systemd/system/

BUOC 2 — tren may dao:
  ./run config   -> chon 2 (qua relay) -> nhap relay.tencuaban.com
  ./run start

---------------------------------------------------------------------
3. BA LOP VA GIOI HAN THAT
---------------------------------------------------------------------
  Lop 1 (pattern/port): da lam — port 443, TLS, frame padding, jitter.
    Khong lam duoc: ket noi TCP van song lau, van la outbound deu dan.
  Lop 2 (IP/ASN dich): da lam bang relay — provider chi thay domain cua ban.
    Gioi han: chinh con VPS relay la diem lo. No o dau thi provider cua no
    thay traffic toi pool. Chon VPS khong co AUP chat, dung 2-3 relay luan
    phien, doi relay dinh ky.
  Lop 3 (handshake): da lam — uTLS gia JA3/JA4 cua Chrome, TLS 1.3.
    Relay server con tra ve trang nginx that neu bi do (active probing),
    nen mot ket noi la khong phan biet duoc.

  Thu khong fix duoc bang network: CPU 100% sustained, nhiet, tien dien,
  traffic deu dan toi 1 IP trong nhieu gio. Giam bang --cpu-threads thap
  va chay theo khung gio.

---------------------------------------------------------------------
4. LENH
---------------------------------------------------------------------
  ./run            menu
  ./run start      chay theo srbm.conf
  ./run config     sua cau hinh
  ./run server     relay server
  ./run service    in unit systemd
  ./run status     xem tien trinh
  ./run stop       dung
  ./run log        xem log
  ./run cert       tao cert tu ky (CHI de test noi bo)

---------------------------------------------------------------------
5. LUU Y
---------------------------------------------------------------------
  - Miner goc cua doktor83, giu nguyen khong sua. Dev fee cua tac gia
    van nhu ban goc.
  - Dung tren may cua ban / VPS ban tra tien. Doc ToS cua provider truoc:
    phan lon cam dao coin, vi pham la khoa may.
  - Cert tu ky (./run cert) chi de test noi bo. Dung ra internet la tu to cao.
=====================================================================
