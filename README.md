# Builder Recovery

GitHub Actions workflow untuk build recovery Android dengan pilihan **TWRP**, **PBRP**, atau **OrangeFox**. Build dijalankan manual dari menu **Actions → Build recovery → Run workflow**. Satu run membangun satu jenis recovery; jalankan ulang untuk jenis lainnya.

Default contoh sudah diatur ke **PBRP untuk Xiaomi surya**: device `surya`, vendor `xiaomi`, device tree `cnykhubs/android_device_xiaomi_surya-pbrp` pada branch `android-12.1`.

## Menjalankan build

Isi input berikut saat menjalankan workflow:

- **recovery**: `twrp`, `pbrp`, atau `orangefox` (default `pbrp`).
- **device** dan **device_vendor**: default `surya` dan `xiaomi`.
- **device_tree_repo** dan **device_tree_branch**: default repo yang disebut di atas dan branch `android-12.1`. Ganti jika memakai tree lain; repo boleh dikosongkan jika tree sudah disediakan oleh manifest/local manifest.
- **vendor_tree_repo** dan **kernel_tree_repo**: opsional jika tree tersebut tidak disediakan manifest. Branch default-nya `main`; ubah jika repo memakai branch lain.
- **local_manifest_repo**: opsional, repo HTTPS yang berisi satu atau beberapa file `*.xml` di root. Gunakan ini untuk mengambil dependency melalui `repo`.
- **lunch_target**: opsional. Jika kosong, target default dibuat dari recovery dan codename.
- **manifest_url** dan **manifest_branch**: opsional untuk memakai manifest/branch lain. Jika mengisi URL custom, isi branch-nya juga.

Path checkout default:

- Device tree: `device/<device_vendor>/<device>`
- Vendor tree: `vendor/<device_vendor>/<device>`
- Kernel tree: `kernel/<device_vendor>/<device>`

Path tersebut dapat diubah melalui input `*_tree_path`. Jangan mengisi tree yang sama sekaligus melalui repo langsung dan local manifest.

## Manifest dan target default

| Recovery | Manifest default | Branch default | Target lunch default |
| --- | --- | --- | --- |
| TWRP | `minimal-manifest-twrp/platform_manifest_twrp_aosp` | `twrp-12.1` | `twrp_<device>-eng` |
| PBRP | `PitchBlackRecoveryProject/manifest_pb` | `android-12.1` | `twrp_surya-eng` untuk tree contoh; selain itu `pb_<device>-eng` |
| OrangeFox | `OrangeFox/Manifest` di GitLab | `fox_12.1` | `twrp_<device>-eng` |

Branch default hanya titik awal; pastikan manifest, device tree, vendor blobs, dan kernel cocok dengan basis Android serta perangkat. Pada tree contoh, branch `android-12.1` mendefinisikan product `twrp_surya`, sehingga target default-nya `twrp_surya-eng`; branch tree `android-10.0` memakai `omni_surya-eng` (samakan juga `manifest_branch` ke `android-10.0`). Untuk tree/perangkat lain, sesuaikan `lunch_target`. Jika memilih TWRP atau OrangeFox, gunakan tree yang kompatibel dengan recovery tersebut. Target build default adalah `recoveryimage`; tersedia juga `bootimage` dan `vendorbootimage`.

Workflow mengatur `ALLOW_MISSING_DEPENDENCIES=true`. Untuk OrangeFox, workflow juga mengatur `FOX_BUILD_DEVICE=<device>` dan `FOX_BUILD_TYPE=Unofficial`.

## Optimasi kecepatan

Workflow memakai sync paralel (`sync_jobs` default 8), build paralel (`build_jobs` default 4), dan cache compiler **ccache 10 GB**. Cache disimpan juga saat build gagal agar kompilasi berikutnya bisa memakai hasil yang sudah dibuat. Run pertama tetap perlu mengunduh source; run ulang untuk recovery dan device yang sama biasanya lebih cepat. Jika runner kehabisan RAM, turunkan `build_jobs` ke 2.

## Hasil build dan runner

File recovery yang ditemukan di `out/target/product/<device>` akan diunggah sebagai artifact Actions bernama `recovery-<recovery>-<device>-<run>`, bersama checksum `SHA256SUMS`. Unduh artifact dari halaman run setelah build selesai.

Runner GitHub-hosted dibersihkan dari beberapa SDK besar sebelum build, tetapi build Android tetap membutuhkan ruang disk dan RAM besar. Jika runner hosted kehabisan resource, pilih `self-hosted` dan siapkan runner **Linux x86_64** yang memiliki label standar `self-hosted`, `Linux`, `X64`, serta ruang disk/RAM yang cukup. Dependency dipasang dengan `apt`, jadi runner perlu akses `sudo`.

Workflow ini menyediakan kerangka build generik; ia tidak menambahkan atau memperbaiki konfigurasi khusus perangkat, proprietary blobs, dependency kernel, atau nilai `lunch` yang salah. Source manifest/tree menjalankan skrip build, jadi gunakan repo yang tepercaya—terutama pada runner self-hosted. Untuk repo privat, tambahkan mekanisme autentikasi yang sesuai di workflow sebelum digunakan; jangan menaruh token langsung di input atau file workflow.
