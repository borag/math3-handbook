---
title: Notlar
source: content/N2-multivariable-calculus/05-chain-rule/notes.md
source_hash: "473287a2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Euler'in 1755 tarihli diferansiyel hesap ders kitabı, iki ya da daha çok değişkenli fonksiyonları ve onların diferansiyellerini ele alır [@euler1755]. Kitap, Euler özdeşliği dediğimiz homojen fonksiyonlar teoremini içerir (@prop:euler-homogeneous). Euler ve ondan sonra gelenler, kısmi türevler için zincir kuralını @eq:chain-classical içindeki klasik biçimiyle, diferansiyellerle ve doğrusal dönüşüm kavramı olmadan kullandı.

Carl Jacobi, 1841'de $n$ değişkenli $n$ fonksiyonun kısmi türevlerinin determinantını inceledi [@jacobi1841]. Jacobi buna fonksiyonel determinant dedi; bugün buna Jacobi determinantı denir. Bileşkeler için @eq:chain-det kuralı bu kuramın bir parçasıdır.

Türevin bir doğrusal dönüşüm olarak ele alınması daha sonra, yirminci yüzyılın başında Fréchet ve başkalarının çalışmalarıyla geldi ve zincir kuralına @thm:chain-rule-rn içindeki kısa biçimi kazandırdı. Jean Dieudonné analiz dersini ortalama değer teoremine değil, ortalama değer eşitsizliğine (@thm:mean-value-inequality) dayandırdı. Değerleri $\mathbb{R}^m$ içinde ya da sonsuz boyutlu bir uzayda olan dönüşümler için yalnızca eşitsizlik geçerlidir [@dieudonne1960]. Jacques Hadamard 1906'da, her noktasında Jacobi matrisi tersinir olan bir dönüşümün ne zaman bire bir örten olduğunu sordu [@hadamard1906]; @exr:chain-hadamard alıştırması onun yanıtını verir.

## Buradan nereye

Bölüm 6, bir doğru parçası boyunca ikinci türevleri elde etmek için zincir kuralını iki kez uygular ve bunlarla birkaç değişkenli Taylor formülünü elde eder. Bölüm 8, ters fonksiyon teoreminin ispatında ortalama değer eşitsizliğini ve @sec:chain-matrices kısmındaki ters dönüşümün Jacobi matrisi kuralını kullanır. Kutupsal ve küresel dönüşümlerin determinantları olan $r$ ve $\rho^2 \sin\varphi$, Bölüm 11'de katlı integrallerde değişken değiştirmenin çarpanları olarak geri döner. Kutupsal, silindirik ve küresel koordinatlar, diferansiyel denklemler ciltlerinde daireler ve yuvarlar üzerindeki ısı ve dalga denklemlerinin de zeminidir.

## Başka kitaplar

[@spivak1965, Bölüm 2], zincir kuralını aynı kalan terim tahminiyle birkaç satırda ispatlar. [@rudin1976, Bölüm 9], $\mathbb{R}^n$ uzayları arasındaki dönüşümler için zincir kuralını ve ortalama değer eşitsizliğini, burada olduğu gibi operatör normlarıyla ele alır. [@munkres1991, Bölüm 2] ve [@hubbard2015, Bölüm 1], zincir kuralının matrislerle yazılmış birçok çözümlü örneğini verir.
