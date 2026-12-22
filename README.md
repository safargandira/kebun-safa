# kebun-safa
Web statis katalog bunga dengan _flipbook_ yang di-_deploy_ otomatis Cloudflare melalui Github Actions. Katalog ini berisikan gambar bunga-bunga yang ada di kebun mama.
Pengguna dapat membalik halaman seperti buku fisik maupun menggunakan navigator.

## Preview
<img src="./assets/images/ss preview.jpeg" alt="SS Preview" width="300" height="700"> <img src="./assets/images/ss preview 2.jpeg" alt="SS Preview" width="300" height="700">

## Getting Started
### Prerequisites

* ***Cloudflare Account***: (https://www.cloudflare.com/)
* ***Cloudflare API Token (Workers)***:
  Profile -> Settings -> API credentials -> API tokens -> create token -> Policies: Edit Cloudflare Workers -> create
* ***Cloudflare Account ID***: 
  CMD/CTRL + K -> type: account ID -> copy

### Set Up & Deployment
* Buat project workers baru di Cloudflare.
* Masukkan API token dan account ID ke Github Secrets.
* Push ke branch **main**.

## Workflows
<img src="./assets/images/diagram kebun.jpg" alt="Diagram Github Actions" width="400">

Workflow aktif secara otomatis saat ada event **push** ke branch **main**.
