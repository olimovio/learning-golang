# Go dasturi anatomiyasi

Keling, birinchi Go dasturimizni yozamiz, uning ichki tuzilishini tushunib olamiz hamda ishga tushirish va kompilyatsiya qilishni ko'rib chiqamiz.

## `main.go`

```go
package main

import "fmt"

func main() {
	var name string
	fmt.Scanln(&name)
	fmt.Println("Salom", name)
}
```

## Asosiy qismlar va orqa tomondagi mexanizm

* **`package main`** — fayl qaysi paketga tegishli ekanini bildiradi. Go kompilyatori faqat `main` paketidan bajariluvchi (*executable*) dastur yasaydi; boshqa nom bersangiz, uni kutubxona deb qabul qiladi.
* **`import "fmt"`** — standart formatlash va kirish/chiqish kutubxonasi. Go'da ishlatilmagan `import` kompilyatsiya xatosi beradi (ortiqcha kod qolmasligi uchun).
* **`func main()`** — dasturning kirish nuqtasi (*entry point*). Dastur ishga tushganda birinchi bo'lib aynan shu funksiya chaqiriladi.
* **`fmt.Scanln(&name)`** — foydalanuvchidan qiymat olib, `&` (pointer) orqali to'g'ridan-to'g'ri `name` o'zgaruvchisining **xotira manziliga** yozadi.
* **`fmt.Println(...)`** — ma'lumotni ekranga chiqarib, oxiriga yangi qator (`\n`) qo'shadi.
* **Qiymat (`"Salom"`)** — matn (`string`) qiymati. Go'da stringlar xotirada o'zgarmas (*immutable*).
* **Qavslar (`{}`)** — funksiya tanasini o'rab turadi. Ochiluvchi `{` qavs `func main()` bilan **bir qatorda** bo'lishi shart.
* **Nuqta-vergul (`;`)** — Go'da qo'lda yozish shart emas; kompilyatorning *lexer* bosqichi qator oxiriga o'zi avtomatik qo'shadi.

## Ishga tushirish (`go run`)

Kodini `.go` kengaytmasi bilan saqlab (`main.go`), terminalda ishga tushiramiz:

```bash
go run main.go
```

```text
Go
Salom Go
```

> **`go run`** — kodni vaqtinchalik papkada kompilyatsiya qilib, darhol ishga tushiradi va tayyor binary fayl qoldirmaydi.

## Kompilyatsiya qilish (`go build`)

Dasturni alohida ishga tushiriladigan binary fayl sifatida saqlash uchun `go build` ishlatiladi:

```bash
go build main.go
ls
```

```text
main    main.go
```

Endi hosil bo'lgan binary faylni to'g'ridan-to'g'ri ishga tushiramiz:

```bash
./main
```

```text
Go
Salom Go
```

Keyingi qismda Go'ning **ma'lumot turlari** va ularning **xotiradagi ko'rinishi** bilan tanishamiz.