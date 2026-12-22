---
title: Neden bir ispat sistemi
source: content/F2-logic/03-propositional-deduction/01-pnd-why.md
source_hash: "7193ae81"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir doğruluk tablosu bir formülün totoloji olup olmadığına karar verir ve Bölüm 2 bu kararı birçok durumda hızlandırdı. O hâlde neden yine de ispatlar istiyoruz? Bu kısım üç neden verir, sonra bir ispat sisteminin neyi sağlaması gerektiğini söyler.

## Tablonun üç sınırı

İlk sınır büyüklüktür. $n$ değişkenli bir formülün tablosunda $2^n$ satır vardır (@alg:plf-truth-table). $\varphi$, 40 değişkenli herhangi bir formül olsun. $\varphi \to \varphi$ tablosunun $2^{40}$ satırı vardır, yani yaklaşık $10^{12}$. Oysa bunun neden totoloji olduğunun gerekçesi tek satıra sığar: $\varphi$ doğruysa $\varphi$ doğrudur. Bir ispat formülün biçimini kullanabilir, tablo kullanamaz.

İkinci sınır niceleyicilerdir. Bölüm 5, $\forall x\, (P(x) \to P(x))$ gibi formüller ekler. Bu formülde $x$ değişkeni, sonsuz olabilen bir kümenin üzerinde dolaşır. Böyle bir formülün sonlu bir tablosu yoktur. Ama “herhangi bir $x$ alın; $P(x)$ ise $P(x)$” savı hâlâ kısa bir ispattır. Yalnızca hesaplayan yöntemler birinci mertebeden mantığa ulaşamaz, ispatlayan yöntemler ulaşır. Bölüm 6 bu bölümün kurallarını niceleyicilere genişletir.

Üçüncü sınır güvendir. Tablo “totoloji” ya da “totoloji değil” cevabını verir ve okurun izleyebileceği bir gerekçe vermez. İspat bir adımlar zinciridir ve her adım kendi başına kontrol edilebilir. F1 ispatı şöyle tanımladı: her önermesi bir varsayım, bilinen bir olgu ya da kendinden öncekilerden bir mantık kuralıyla çıkan önermelerden oluşan bir dizi (@def:proof). Bu tanım “mantık kuralı”nın ne olduğunu açık bırakır. F1'in okuru modus ponens'i, durumlara ayırarak ispatı ve çelişkiyle ispatı, F1, Bölüm 1'in doğruluk tablolarıyla uyuştukları için kabul etti. Bu bölüm kuralların listesini açık ve sonlu yapar.

## Bir ispat sistemi neyi sağlar

Önerme mantığı için bir ispat sistemi, ispat denen nesnelerden oluşan bir küme belirler. Her ispat için hangi formülü hangi varsayımlardan ispatladığını söyler. Sistemden dört şey isteriz.

1. Her ispat, sabit bir kural listesiyle formüllerden kurulan sonlu bir nesnedir.
2. Bir nesnenin, verilen varsayımlardan $\varphi$'nin ispatı olup olmadığı bir algoritmayla, nesnenin büyüklüğüyle yavaş artan bir sürede kontrol edilebilir.
3. Sistem sağlamdır: $\Gamma$'dan ispatladığı her formül, $\Gamma$'nın bir anlamsal sonucudur (@def:plf-consequence).
4. Sistem tamdır: $\Gamma$'nın her anlamsal sonucunun $\Gamma$'dan bir ispatı vardır.

@sec:pnd-trees kısmında tanımlanan doğal çıkarımın dört özelliği de vardır. @sec:pnd-checking kısmı 2. özellik için algoritmayı verir, Bölüm 4 de 3. ve 4. özellikleri ispatlar. 2. özellik, Lean gibi bir ispat asistanının ihtiyaç duyduğu özelliktir: F4 matematik teoremlerini Lean'de ifade eder ve Lean her ispatı bu türden bir programla kontrol eder.

1\. ve 2. özellikler bir ispatın nasıl bulunacağı hakkında hiçbir şey söylemez. Bir totolojinin türetimi, yukarıdaki $\varphi \to \varphi$ örneğindeki gibi, tablosundan çok daha kısa olabilir. Ama her totoloji için kısa bir ispat bulan bir yöntem bilinmez ve Bölüm 2'nin SAT ile ilgili soruları burada yeni bir biçimde geri gelir. Bu kitap onları daha fazla ele almaz.

## İki dil

Türetim matematiksel bir nesnedir, bir formül ağacıdır ve türetimler hakkında teoremler ispatlarız. Dolayısıyla @fig:plf-object-meta içindeki gibi iki dil iş başındadır. Türetimin formülleri nesne dilindedir. “Bu ağaç, $\Gamma$'dan $\varphi$'nin bir türetimidir” ya da “her türetimin sonlu sayıda varsayımı vardır” gibi türetimler hakkındaki savlar üst dildedir. Üst dil, Türkçe ile F1'in matematiğidir. @sec:pnd-trees kısmındaki $\vdash$ sembolü, Bölüm 1'deki $\models$ gibi üst dile aittir. $\to$ bağlacı nesne diline aittir. Bu bölümün büyük bir kısmı ikisini ilişkilendirir: @sec:pnd-and-implies kısmındaki ${\to}\mathrm{I}$ kuralı, üst dilin bir olgusu olan, $\varphi$'den $\psi$'nin bir türetimini $\varphi \to \psi$ formülünün bir türetimine çevirir.

::: check chk:pnd-why
1. $(p_1 \wedge \dots \wedge p_{30}) \to p_1$ formülünün tablosunda kaç satır vardır? Bunun neden totoloji olduğuna tek satırlık bir gerekçe verin.
2. Şunlardan hangileri nesne dilindedir: $p \to q$, “$p \to q$ bir totolojidir”, $\{p\} \models q$?
3. Bir sistem her formülü ispatlıyor. Dört özellikten hangileri sağlanmaz?
:::
