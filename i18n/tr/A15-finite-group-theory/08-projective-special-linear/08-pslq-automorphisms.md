---
title: "Otomorfizmalar"
source: content/A15-finite-group-theory/08-projective-special-linear/08-pslq-automorphisms.md
source_hash: "9f31b451"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısım 7.7'de dış otomorfizma grubu, basit bir grubun hemen üzerinde kaç grup bulunduğunu ölçüyordu. $\mathrm{PSL}_n(q)$ için, iç olmayan otomorfizmaların üç doğal türü vardır.

::: definition def:pslq-automorphisms (Köşegen, cisim ve diyagram otomorfizmaları) {lean="none: not in Mathlib"}
$q = p^f$ ve $\varphi(x) = x^p$ olsun. Aşağıdaki dönüşümler $\mathrm{SL}_n(q)$ grubunun otomorfizmalarıdır. Skaler matrisleri skaler matrislere gönderirler, dolayısıyla $\mathrm{PSL}_n(q)$ grubunun otomorfizmalarını verirler.

1. *Köşegen otomorfizma*, bir $h \in \mathrm{GL}_n(q)$ köşegen matrisiyle $g \mapsto hgh^{-1}$ dönüşümüdür.
2. $g$'nin bütün elemanlarına bir $\varphi^j$ kuvvetini uygulayan dönüşüme **cisim otomorfizması** (field automorphism) denir.
3. $g^T$ devrik matris olmak üzere $g \mapsto (g^T)^{-1}$ dönüşümüne **diyagram otomorfizması** (graph automorphism) denir.
:::

Köşegen matrisler ve $\mathrm{SL}_n(q)$, $\mathrm{GL}_n(q)$ grubunu üretir. Demek ki köşegen ve iç otomorfizmalar, $\mathrm{PGL}_n(q)$ grubunun elemanlarıyla eşlemelerin grubunu üretir. Diyagram otomorfizması bir noktanın sabitleyenini, $n - 1$ boyutlu bir alt uzayın sabitleyenine gönderir. *Çizge* sözcüğü, gruba bağlanan ve yan yana $n - 1$ köşesi olan bir diyagramın bir simetrisini anlatır. $n = 2$ için yeni bir şey elde etmeyiz:
$$
(g^T)^{-1} = JgJ^{-1} \quad\text{burada } J = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix} \text{ ve } g \in \mathrm{SL}_2(q) .
$$ {#eq:pslq-inverse-transpose}

## n = 2 durumu

$\mathrm{P}\Gamma\mathrm{L}_2(q)$, $\mathbb{F}_q$ üzerindeki projektif doğrunun şu permütasyonlarının grubu olsun:
$$
x \mapsto \frac{a\varphi^j(x) + b}{c\varphi^j(x) + d}, \qquad ad - bc \ne 0, \quad 0 \le j < f,
$$ {#eq:pslq-semilinear}
burada $\varphi(\infty) = \infty$'dur. Bu bir gruptur, çünkü $\varphi^jg\varphi^{-j}$, katsayılarına $\varphi^j$ uygulanmış $g$ dönüşümüdür. $\varphi^j \in \mathrm{PGL}_2(q)$ ise $\varphi^j = 1$'dir, çünkü $\mathrm{PGL}_2(q)$'da $0$, $1$ ve $\infty$'u yalnızca birim dönüşüm sabit bırakır. Demek ki $\mathrm{P}\Gamma\mathrm{L}_2(q)$ grubunun $f\,q(q^2 - 1)$ elemanı vardır.

::: theorem thm:pslq-aut-two (Boyut ikide otomorfizmalar) {lean="none: not in Mathlib"}
$q = p^f \ge 2$ ve $G = \mathrm{PSL}_2(q)$ olsun. $d = \gcd(2, q - 1)$ olsun; bu, yukarıdaki matris elemanı değildir. $G$'nin her $\alpha$ otomorfizması için, bütün $g \in G$'ler için $\alpha(g) = \tau g\tau^{-1}$ olan tam olarak bir $\tau \in \mathrm{P}\Gamma\mathrm{L}_2(q)$ vardır. Demek ki
$$
\operatorname{Aut}(G) \cong \mathrm{P}\Gamma\mathrm{L}_2(q) \qquad\text{ve}\qquad \operatorname{Aut}(G)/\operatorname{Inn}(G) \cong \mathbb{Z}/d \times \mathbb{Z}/f .
$$ {#eq:pslq-out-two}
:::

::: proof
*İspatın planı.* Bir otomorfizma Sylow $p$-alt gruplarını permüte eder ve bunlar projektif doğrunun noktalarına karşılık gelir. Demek ki noktaların bir permütasyonundan gelir. $\mathrm{PGL}_2(q)$'nun bir elemanıyla çarptıktan sonra bu permütasyon $\infty$, $0$ ve $1$'i sabit bırakır. Sonra toplamları ve çarpımları koruduğunu gösteriyoruz. Bütün alt grupların listesine gerek duymuyoruz.

*Adım 1: noktaların bir permütasyonu.* $\alpha$ otomorfizması, mertebesi $q$ olan bir alt grubu, mertebesi $q$ olan bir alt gruba gönderir. Demek ki Sylow $p$-alt gruplarını permüte eder. @thm:pslq-partition gereğince bunlar $U_x$ gruplarıdır ve $x \mapsto U_x$ birebir örten bir dönüşümdür, çünkü $U_x$'in sabit bıraktığı tek nokta $x$'tir. $\sigma$'yı $\alpha(U_x) = U_{\sigma(x)}$ ile tanımlayın. Bu, $X$'in bir permütasyonudur. $gU_xg^{-1} = U_{gx}$'tir, dolayısıyla
$$
U_{\sigma(gx)} = \alpha(gU_xg^{-1}) = \alpha(g)U_{\sigma(x)}\alpha(g)^{-1} = U_{\alpha(g)\sigma(x)} .
$$
Demek ki permütasyon olarak $\sigma g = \alpha(g)\sigma$'dır, yani $\alpha(g) = \sigma g\sigma^{-1}$'dir. $\sigma'$ aynı özelliği taşıyorsa $\rho = \sigma^{-1}\sigma'$, $G$'nin bütün elemanlarıyla değişmelidir. Demek ki $\rho$, her $x$ için $U_x$'in tek sabit noktasını kendisine gönderir ve $\rho = 1$'dir. Bu yüzden $\sigma$ tektir.

Demek ki $\operatorname{Aut}(G)$, $X$'in $G$'yi normalleyen permütasyonlarının $\mathcal{N}$ grubuna izomorftur. $\mathcal{N}$ grubu $\mathrm{PGL}_2(q)$'yu içerir. $\varphi$'yi de içerir, çünkü $\varphi$ kareleri karelere gönderir.

*Adım 2: üç sabit nokta.* $\sigma \in \mathcal{N}$ olsun. $\mathrm{PGL}_2(q)$, 3 kat geçişli olduğundan (@prop:prim-pgl2) $\tau = h\sigma$'nın $\infty$, $0$ ve $1$'i sabit bıraktığı bir $h \in \mathrm{PGL}_2(q)$ vardır. $\tau$'nun $\varphi$'nin bir kuvveti olduğunu göstermeliyiz.

*Adım 3: toplamlar.* $\tau$, $G$'yi normallediğinden ve $\infty$'u sabit bıraktığından $U_\infty$'u normaller. Demek ki her $b \in \mathbb{F}_q$ için, bütün $x$'ler için $\tau(x + b) = \tau(x) + b'$ olan bir $b'$ vardır. $x = 0$ alarak $b' = \tau(b)$ elde ederiz. Demek ki $\tau(x + b) = \tau(x) + \tau(b)$'dir.

*Adım 4: çarpımlar.* Aynı biçimde $\tau$, $G_{0,\infty} = \{x \mapsto sx : s \in S\}$'yi normaller. Demek ki $s \in S$ için, bütün $x$'ler için $\tau(sx) = s'\tau(x)$ olan bir $s'$ vardır. $x = 1$ alarak $s' = \tau(s)$ elde ederiz. Demek ki $s$ bir kare ise $\tau(sx) = \tau(s)\tau(x)$'tir. Şimdi $c \in \mathbb{F}_q$ herhangi bir eleman olsun. $q$ çift sayı ise $c$ bir karedir. $q$ tek sayı ise
$$
c = \Bigl(\frac{c + 1}{2}\Bigr)^2 - \Bigl(\frac{c - 1}{2}\Bigr)^2
$$ {#eq:pslq-difference-squares}
karelerin bir farkıdır ve Adım 3 yine $\tau(cx) = \tau(c)\tau(x)$ verir. Demek ki $\tau$, $\mathbb{F}_q$ cisminin bir otomorfizmasıdır. @prop:pslq-finite-field gereğince $\varphi$'nin bir kuvvetidir.

*Adım 5: bölüm grubu.* $\mathcal{N} = \mathrm{P}\Gamma\mathrm{L}_2(q)$ olduğunu gösterdik. İç otomorfizmalar $G$'ye karşılık gelir. $\zeta$, $\mathbb{F}_q^\times$ grubunun bir üreteci ve $\delta(x) = \zeta x$ olsun. $\mathrm{PGL}_2(q)/G$ bölüm grubunun mertebesi $d$'dir ve onu $\delta$ üretir. $\varphi\delta\varphi^{-1}(x) = \zeta^px$'tir ve $\zeta^p/\zeta = \zeta^{p-1}$ bir karedir. $p$ tek sayı ise $p - 1$ üssü çift sayıdır, $p = 2$ için her eleman bir karedir. Demek ki $\delta$ ile $\varphi$, $G$ modülünde birbiriyle değişmelidir. $\varphi$'nin 1'den farklı hiçbir kuvveti $\mathrm{PGL}_2(q)$'da olmadığından $\mathcal{N}/G$ bölüm grubu, $\delta$ ve $\varphi$'nin ürettiği grupların direkt çarpımıdır.
:::

İspat her $q$ için, $q = 2$ ve $3$ olan çözülebilir gruplar için de geçerlidir. $q = 5$ için, mertebesi 120 olan $\operatorname{Aut}(A_5) \cong \mathrm{PGL}_2(5)$ grubunu verir. @thm:gfit-aut-symmetric gereğince bu grup $S_5$'tir.

::: example ex:pslq-ten-points (Mertebesi 720 olan üç grup)
$q = 9$ olsun; o zaman $d = f = 2$ ve $G = \mathrm{PSL}_2(9) \cong A_6$'dır. $\mathrm{P}\Gamma\mathrm{L}_2(9)$ otomorfizma grubunun 1440 elemanı vardır ve $\mathrm{P}\Gamma\mathrm{L}_2(9)/G \cong \mathbb{Z}/2 \times \mathbb{Z}/2$'dir. Demek ki $G$ ile $\mathrm{P}\Gamma\mathrm{L}_2(9)$ arasında mertebesi 720 olan tam olarak üç grup vardır, bkz. @fig:pslq-automorphisms:

1. $\mathrm{PGL}_2(9)$, $x \mapsto \zeta x$'i içerir; burada $\zeta = 1 + i$ bir kare değildir.
2. İkinci grup $x \mapsto x^3$'ü içerir. Bu grup $S_6$'dır. Çünkü $S_6$, @thm:pslq-isomorphisms teoreminin ispatındaki on yarılama üzerinde sadık olarak etki eder ve orada $(a_1\, a_2)$, $r + si \mapsto -r + si = -(r + si)^3$ olarak etki eder. $-1 = i^2$ bir kare olduğundan bu dönüşüm, $G$ ile $x \mapsto x^3$'ün çarpımındadır.
3. Üçüncü grup $x \mapsto \zeta x^3$'ü içerir. Ona $M_{10}$ denir.

Böylece @ex:gfit-a6 örneğindeki gruplar somutlaşmış olur. @exr:pslq-m10 alıştırmasında bunlardan hiçbir ikisinin izomorf olmadığını gösteriyoruz. $A_6$'nın $x \mapsto \zeta x$ otomorfizması $S_6$'dan gelmez. Bu, @thm:gfit-s6 teoremindeki istisnai otomorfizmanın projektif doğru üzerindeki görünümüdür.
:::

::: figure fig:pslq-automorphisms {fig=a15-pslq-automorphisms width=0.8}
$\mathrm{PSL}_2(9)$ ile $\mathrm{P}\Gamma\mathrm{L}_2(9)$ arasındaki gruplar. Her çizgi, indeksi 2 olan bir kapsamadır ve etiketi, küçük olan grupla birlikte büyük olanı üreten bir dönüşümdür. Burada $\zeta = 1 + i$, $\mathbb{F}_9^\times$ grubunu üretir.
:::

## Genel durum

$n \ge 3$ için diyagram otomorfizması öteki türlerin bir çarpımı değildir (@exr:pslq-inverse-transpose). Schreier ve van der Waerden başka bir şey olmadığını ispatladı: $\mathrm{PSL}_n(q)$ grubunun her otomorfizması bir iç, bir köşegen, bir cisim ve bir diyagram otomorfizmasının çarpımıdır [@schreierwaerden1928]. Demek ki $d = \gcd(n, q - 1)$ olmak üzere $\operatorname{Aut}/\operatorname{Inn}$ bölüm grubunun mertebesi $2df$'dir. Bunu burada ispatlamıyoruz. İki izomorfizmayla test edebiliriz: $\mathrm{PSL}_3(2) \cong \mathrm{PSL}_2(7)$ için ve $\mathrm{PSL}_4(2) \cong A_8$ için iki yan da 2 der.

$\mathrm{PSL}_n(q)$ grubunun [[schur-multiplier|Schur çarpanı]] da bilinir. $\mathrm{PSL}_n(q)$ basit ise $\mathrm{SL}_n(q)$, onun, çekirdeğinin mertebesi $d$ olan mükemmel bir merkezî genişlemesidir. Çoğu durumda bu en büyüğüdür, dolayısıyla çarpan, mertebesi $d$ olan devirli bir gruptur. $n$ ve $q$'nun küçük olduğu, çarpanın daha büyük olduğu birkaç istisna vardır [@wilson2009, Bölüm 3]. $n = 2$ için bu sorunun incelenmesi Schur'a kadar gider [@schur1907]. Bu olguları burada ispatlamıyoruz. $\mathrm{PSL}_2(5) \cong A_5$ için $d = 2$'dir ve bu, @prop:tnsf-a5-cover ile uyuşur. Aynı grup, $d = 1$ olan $\mathrm{PSL}_2(4)$'tür. Demek ki $q = 4$ istisnalardan biridir.

::: check chk:pslq-automorphisms
1. $\mathrm{PSL}_2(8)$'in otomorfizma grubunun mertebesi nedir? Hangi $q \le 13$ için $\mathrm{PSL}_2(q)$ grubunun her otomorfizması içtir?
2. $g$, bir $f$ doğrusal formu için, merkezi $\langle a \rangle$ ve ekseni $\ker f$ olan bir transveksiyon olsun. $(g^T)^{-1}$'in merkezi ve ekseni nedir?
3. $\mathbb{F}_7$'nin $\tau(x) = x^5$ dönüşümü 0'ı ve 1'i sabit bırakır ve çarpımları korur. Neden ispattaki $\tau$ dönüşümlerinden biri değildir?
:::
