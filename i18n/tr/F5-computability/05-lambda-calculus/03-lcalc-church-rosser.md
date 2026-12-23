---
title: "Church-Rosser teoremi"
source: content/F5-computability/05-lambda-calculus/03-lcalc-church-rosser.md
source_hash: "586b8af7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İki redeksi olan bir terim iki farklı yolla indirgenebilir. Bu iki yol iki farklı normal biçimde bitebilseydi, bir terimin tek bir değeri olmazdı. Bu kısımda bunun olamayacağını ispatlıyoruz.

::: theorem thm:lcalc-church-rosser (Church-Rosser teoremi) {lean="none: the proof needs parallel reduction, and it is long"}
$M \twoheadrightarrow_\beta N_1$ ve $M \twoheadrightarrow_\beta N_2$ ise, $N_1 \twoheadrightarrow_\beta P$ ve $N_2 \twoheadrightarrow_\beta P$ olacak şekilde bir $P$ terimi vardır.
:::

**Church-Rosser teoremi** (Church-Rosser theorem), β-indirgemenin konfluentliği olarak da adlandırılır. Tek bir adım bir eşkenar dörtgeni kapatsaydı, yani $N_1 \to_\beta P$ ve $N_2 \to_\beta P$ olsaydı, bu eşkenar dörtgenler iki indirgemeyi birlikte döşerdi. Ama bir adım bir redeksi kopyalayabilir ve o zaman öbür tarafla buluşmak için iki adım gerekir (@fig:lcalc-diamond içindeki sol resim). Tait ve Martin-Löf'ten gelen çare, kopyaları birlikte indirgemektir.

*Paralel indirgeme* $M \Rightarrow N$ dört kuralla tanımlanır:

1. $x \Rightarrow x$;
2. $M \Rightarrow M'$ ise $\lambda x.\, M \Rightarrow \lambda x.\, M'$;
3. $M \Rightarrow M'$ ve $N \Rightarrow N'$ ise $M N \Rightarrow M' N'$;
4. $M \Rightarrow M'$ ve $N \Rightarrow N'$ ise $(\lambda x.\, M) N \Rightarrow M'[N'/x]$.

Böylece $M \Rightarrow N$, $M$'nin redekslerinden oluşan herhangi bir kümeyi aynı anda indirger ve $M \Rightarrow M$ geçerlidir. *Tam açılım* $M^*$ hepsini indirger:
$$ x^* = x, \quad (\lambda x.\, M)^* = \lambda x.\, M^*, \quad ((\lambda x.\, M) N)^* = M^*[N^*/x], \quad (M N)^* = M^* N^* \text{ diğer durumlarda}. $$ {#eq:lcalc-development}

::: figure fig:lcalc-diamond {fig=f5-lcalc-diamond width=1.0}
Solda: her tarafta bir β-adımı eşkenar dörtgeni kapatmaz, çünkü dıştaki adım içteki redeksi kopyalar. Ortada: üçgen, yani $M \Rightarrow N$ ise $N \Rightarrow M^*$. Sağda: $\Rightarrow$ eşkenar dörtgenleri, iki indirgemenin gerdiği dikdörtgeni döşer.
:::

::: proof
1. *$\to_\beta \subseteq\, \Rightarrow\, \subseteq \twoheadrightarrow_\beta$.* Paralel bir adım redekslerini, en içtekinden başlayarak birbiri ardına indirger. Yani $\twoheadrightarrow_\beta$, $\Rightarrow$ bağıntısının yansıyan ve geçişken kapanışıdır.
2. *$M \Rightarrow M'$ ve $N \Rightarrow N'$ ise $M[N/x] \Rightarrow M'[N'/x]$.* $M \Rightarrow M'$ türetimi üzerinden tümevarımla. İş gerektiren tek durum 4. kuraldır: $M = (\lambda y.\, P) Q$ ve $M' = P'[Q'/y]$. Tümevarımla $P[N/x] \Rightarrow P'[N'/x]$ ve $Q[N/x] \Rightarrow Q'[N'/x]$ olur. Bu yüzden 4. kural $M[N/x] \Rightarrow P'[N'/x]\, [\, Q'[N'/x]/y \,]$ verir. @prop:lcalc-substitution gereğince bu, $M'[N'/x]$'tir.
3. *Üçgen: $M \Rightarrow N$ ise $N \Rightarrow M^*$.* $M$ üzerinden tümevarımla. $M = (\lambda x.\, P) Q$ redeksi için ya $N = (\lambda x.\, P') Q'$ ya da $N = P'[Q'/x]$ olur ve $P \Rightarrow P'$, $Q \Rightarrow Q'$ geçerlidir. Tümevarımla $P' \Rightarrow P^*$ ve $Q' \Rightarrow Q^*$ olur. İlk durumda 4. kural $N \Rightarrow P^*[Q^*/x] = M^*$ verir, ikinci durumda ise 2. adım verir. Diğer durumlar doğrudandır.
4. *Döşeme.* 3. adım gereğince $M$'den çıkan iki paralel adım $M^*$'da buluşur. $M = A_0 \Rightarrow A_1 \Rightarrow \dots \Rightarrow A_m = N_1$ ve $M = B_0 \Rightarrow \dots \Rightarrow B_n = N_2$ verilsin. @fig:lcalc-diamond içindeki dikdörtgeni $m n$ eşkenar dörtgenle doldurun. Uzak köşesi $P$'ye hem $N_1$'den hem $N_2$'den ulaşılır ve 1. adım teoremi verir.
:::

::: theorem thm:lcalc-unique-normal-form (Konfluentliğin sonuçları) {lean="none: the proof needs the Church-Rosser theorem, which this library has not stated yet"}
1. $M =_\beta N$ ise $M$ ve $N$'nin ortak bir indirgenmişi vardır: bir $P$ için $M \twoheadrightarrow_\beta P$ ve $N \twoheadrightarrow_\beta P$.
2. Bir terimin, α-denklik farkıyla, en çok bir β-normal biçimi vardır.
3. $M =_\beta N$ ise ve $N$ β-normal biçimdeyse $M \twoheadrightarrow_\beta N$ olur.
4. Birbirinden farklı iki β-normal biçim birbirine β-çevrilemez.
:::

::: proof
1. $M =_\beta N$, iki yönden birinde atılan tek adımlardan oluşan bir $M = M_0, \dots, M_k = N$ zinciridir. $k$ üzerinden tümevarımla, $M$ ile $M_{k - 1}$'in ortak bir indirgenmişi $P$ olsun. $M_{k - 1} \to_\beta M_k$ ise @thm:lcalc-church-rosser, $P$ ile $M_k$'yi birleştirir. Diğer durum doğrudandır.
2. $M$'nin iki normal biçiminin ortak bir indirgenmişi vardır ve bir normal biçim yalnızca kendisine indirgenir.
3. Madde 1 gereğince $M$ ile $N$'nin ortak bir indirgenmişi $P$ vardır ve $N$ normal olduğu için $P = N$ olur.
4. Madde 2'deki gibi, madde 1 kullanılarak.
:::

Madde 4 hesabı tutarlı kılar: $\lambda x y.\, x \ne_\beta \lambda x y.\, y$. Madde 3, bir Church sayısına β-eşit olan bir terimin o Church sayısına indirgendiğini söyler.

## Standartlaştırma

Konfluentlik her indirgemenin normal biçimi bulduğunu söylemez: $(\lambda x.\, y)\, \Omega$ üzerinde uygulamalı sıra hiçbir zaman bulamaz. Bir strateji ise her zaman bulur.

::: theorem thm:lcalc-standardization (Standartlaştırma ve normalleşme) {lean="none: the proof is long and is left to a later pass"}
$M$'nin bir β-normal biçimi $N$ varsa, normal sıra $M$'den $N$'ye sonlu sayıda adımda ulaşır.
:::

::: proof
Bir taslak. Hiçbir adım, daha önce indirgenmiş bir redeksin solunda yer alan bir redeksin artığını indirgemiyorsa, indirgeme *standarttır*. Curry ve Feys'in standartlaştırma teoremi gereğince $M \twoheadrightarrow_\beta N$ ise $M$'den $N$'ye giden standart bir indirgeme vardır [@curry1958]. $N$ normal olsun ve $R$, $M$'nin en soldaki en dıştaki redeksi olsun. İlk adım başka bir redeksi indirgeseydi, $R$'nin artığı kalmaya devam edeceği için sonraki hiçbir adım onu indirgeyemezdi, oysa $N$'nin redeksi yoktur. Aynısı sonraki her adım için de geçerlidir, bu yüzden standart indirgeme normal sıra indirgemesidir.
:::

Böylece normal sıra ancak ve ancak terimin bir normal biçimi varsa durur. @sec:lcalc-equivalence kısmının sayılarla kodladığı arama budur. Bunun bedeli hızdır, çünkü normal sıra indirgenmemiş argümanları kopyalar.

::: check chk:lcalc-church-rosser
1. $(\lambda x.\, x x)((\lambda y.\, y) z)$ teriminin tam açılımını verin ve @fig:lcalc-reduction-graph içindeki her terimin ona tek bir paralel adımda ulaştığını kontrol edin.
2. @thm:lcalc-unique-normal-form teoreminin 2. maddesi konfluentlik olmadan neden bozulur? Dört nesneli küçük bir soyut örnek verin.
:::
