---
title: "Birçok problem için bir teorem"
source: content/N15-several-complex-variables/10-stein-manifolds/01-stei-opening.md
source_hash: "9031664a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\Omega$, $\mathbb{C}^n$'de bir açık küme olsun. Bölüm 6'da $\Omega$ üzerinde şu türden problemler vardır. İlk ikisi @sec:lvpb-cousin kısmındadır, üçüncüsü ise @exr:lvpb-two-functions alıştırmasıdır. @sec:lvpb-cousin-two kısmındaki sıfırlar problemi @sec:stei-consequences kısmında geri gelir.

1. *Kutuplar.* Bir açık örtünün $U_i$ kümeleri üzerinde $m_i$ meromorf fonksiyonları verilmiştir ve her $m_i - m_j$, $U_i \cap U_j$ üzerinde holomorftur. Bütün $m - m_i$'ler holomorf olacak biçimde $\Omega$ üzerinde meromorf bir $m$ fonksiyonu bulun.
2. *Genişleme.* $A = \Omega \cap \{z_n = 0\}$ ve $g$, $A$ üzerinde holomorf bir fonksiyon olsun. $A$ üzerinde $f = g$ olan bir $f \in \mathcal{O}(\Omega)$ bulun.
3. *Bölme.* $f_1, f_2 \in \mathcal{O}(\Omega)$'nın ortak sıfırı olmasın. $a_1f_1 + a_2f_2 = 1$ olan $a_1, a_2 \in \mathcal{O}(\Omega)$'yı bulun.

Bunların her biri bir noktanın yakınında kolaydır. İkincisinde $f$ olarak $g(z_1, \dots, z_{n - 1})$ fonksiyonunu alın. Üçüncüsünde en az bir $f_i$ o noktada $0$ değildir ve $a_i = 1/f_i$, öteki fonksiyon da $0$ alınırsa bir çözüm elde edilir. Problem, çözümleri birleştirmektir.

Her problem [[sheaf|demetlerin]] bir tam dizisidir. Birincisinde $\mathcal{M}$, meromorf fonksiyonların demetidir ve $(m_i)$ verileri $\mathcal{M}/\mathcal{O}$'nun bir global kesitidir. İkincisinde $A$ üzerindeki fonksiyonlar $\mathcal{O}/z_n\mathcal{O}$'nun kesitleridir. Üçüncüsünde $\mathcal{O}^2 \to \mathcal{O}$ dönüşümü $(a_1, a_2) \mapsto a_1f_1 + a_2f_2$'dir ve $\mathcal{R}$ onun bağıntılar demetidir. Bunları @fig:stei-problems içinde görüyorsunuz.

::: figure fig:stei-problems {fig=n15-stei-problems width=1.0}
Üç problem ve tam dizileri. Her satırda veri, üçüncü demetin bir kesitidir. Soru, bunun ikinci demetin bir kesitinden gelip gelmediğidir. Cevap, birinci demetin $H^1$'indedir.
:::

$0 \to \mathcal{K} \to \mathcal{G} \to \mathcal{Q} \to 0$ bu dizilerden biri olsun. @eq:drvf-sheaf-long uzun tam dizisi gereğince bir $s \in \mathcal{Q}(\Omega)$ kesitinin $H^1(\Omega, \mathcal{K})$'de bir $\delta(s)$ görüntüsü vardır ve $s$, ancak ve ancak $\delta(s) = 0$ ise $\mathcal{G}(\Omega)$'dan gelir. Demek ki $H^1(\Omega, \mathcal{K}) = 0$ ise problemin bütün veriler için bir çözümü vardır. Bu, üç problemin hepsi için ortak bir koşuldur ve bunlardaki $\mathcal{K}$ demetleri koherenttir.

::: example ex:stei-obstruction (0 olmayan bir engel)
$f_1 = z$ ve $f_2 = w$ ile $\Omega = \mathbb{C}^2 \setminus \{0\}$ olsun. Bunların $\Omega$ üzerinde ortak sıfırı yoktur. $a_1, a_2 \in \mathcal{O}(\Omega)$ ile $a_1z + a_2w = 1$ olduğunu varsayalım. @cor:hart-isolated gereğince iki fonksiyon da $\mathbb{C}^2$'ye genişler ve orijinde $0 = 1$ elde ederiz. Demek ki çözüm yoktur.

Engel nerededir? $\{z \ne 0\}$ üzerinde $(1/z, 0)$ çözümünü, $\{w \ne 0\}$ üzerinde $(0, 1/w)$ çözümünü alın. Farkları şudur:
$$ \Bigl(\frac{1}{z}, \, -\frac{1}{w}\Bigr) = \frac{1}{zw}\,(w, -z) . $$ {#eq:stei-obstruction}
$z$ ile $w$ arasındaki her bağıntı $(w, -z)$'nin bir katıdır, dolayısıyla $\mathcal{R} \cong \mathcal{O}$'dur ve engel, $H^1(\Omega, \mathcal{O})$'da, $\{zw \ne 0\}$ üzerindeki $1/(zw)$ fonksiyonuyla verilen bir sınıftır. Bu grubu @sec:stei-dolbeault kısmında hesaplarız ve bu sınıfı orada göreceğiz.
:::

Demek ki soru, hangi $X$ uzayları ve hangi demetler için $H^1$ grubunun $0$ olduğudur. Bu bölüm soruyu koherent demetler için cevaplar. İki hazırlığa ihtiyacımız var: yeterince çok global fonksiyonu olan bir manifold sınıfı ve kohomoloji hesaplamak için araçlar.

::: check chk:stei-opening
1. Şu problemin tam dizisini yazın. Ortak sıfırı olmayan $f_1, f_2, f_3 \in \mathcal{O}(\Omega)$ veriliyor. $\sum_i a_if_i = 1$ olan $a_1, a_2, a_3 \in \mathcal{O}(\Omega)$'yı bulun.
2. $\Omega = \mathbb{C}$ ve $0$ yakınında $m_1 = 1/z$, $\mathbb{C} \setminus \{0\}$ üzerinde $m_2 = 0$ kutupları için bir $m$ çözümü verin.
:::
