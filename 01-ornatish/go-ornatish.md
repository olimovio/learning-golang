# Go O'rnatish

Go dasturlash tilini kompyuteringizga o'rnatish bo'yicha qisqa qo'llanma.\
Rasmiy yuklab olish sahifasi: [go.dev/dl](https://www.google.com/search?q=https%3A%2F%2Fgo.dev%2Fdl%2F)

## 1. Linux

`.tar.gz` arxivni yuklab olib, `/usr/local` ga yoying va `PATH` ga qo'shing:

```bash
sudo rm -rf /usr/local/go
sudo tar -C /usr/local -xzf ~/Downloads/go*.linux-amd64.tar.gz

echo 'export PATH=$PATH:/usr/local/go/bin' >> ~/.bashrc
source ~/.bashrc
```

## 2. macOS

* **Rasmiy `.pkg`:** [go.dev/dl](https://www.google.com/search?q=https%3A%2F%2Fgo.dev%2Fdl%2F) dan yuklab olib (Apple Silicon — `arm64`, Intel — `amd64`), ko'rsatmalarga amal qiling (`/usr/local/go` ga o'rnatiladi).
* **Homebrew orqali:**

```bash
brew install go
```

## 3. Windows

* **Rasmiy `.msi`:** [go.dev/dl](https://www.google.com/search?q=https%3A%2F%2Fgo.dev%2Fdl%2F) dan yuklab olib ishga tushiring (`C:\Program Files\Go` ga o'rnatiladi va `PATH` avtomatik qo'shiladi).
* **Winget orqali:**

```powershell
winget install GoLang.Go
```

## Tekshirish

Yangi terminal ochib, quyidagi buyruqni bering:

```bash
go version
```

Natija taxminan shunday chiqishi kerak:

```text
go version go1.xx.x linux/amd64
```