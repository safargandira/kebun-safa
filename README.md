# kebun-safa
Web statis katalog bunga dengan _flipbook_ yang di-_deploy_ otomatis Cloudflare melalui Github Actions. Katalog ini berisikan gambar bunga-bunga yang ada di kebun mama.
Pengguna dapat membalik halaman seperti buku fisik maupun menggunakan navigator.

## Screenshot

## Getting Started
### Prerequisites

* ***Cloudflare Account***: (https://www.cloudflare.com/)
* ***Cloudflare API Token (Workers)***:
  Profile -> Settings -> API credentials -> API tokens -> create token -> Policies: Edit Cloudflare Workers -> create
* ***Cloudflare Account ID***: 
  CMD/CTRL + K -> type: account ID -> copy

### Set Up & Deployment
* Buat project workers baru.
* Masukkan API token ke Github Secrets.
* Push ke branch **main**.

## Workflows

Workflow aktif secara otomatis saat ada event _push_ ke branch _main_.
