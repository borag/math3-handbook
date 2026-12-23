---
title: "Elle sınıf grupları"
source: content/T2-algebraic-number-theory/06-class-group/03-fcls-by-hand.md
source_hash: "2ee0871d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Normu en çok $M_K$ olan idealler bütün sınıfları temsil eder. Bunlardan daha az ideale ihtiyacımız vardır, çünkü bunların her biri asalların bir çarpımıdır ve asallar bütün bilgiyi zaten taşır. Bu kısımda yedi sınıf grubunu kâğıt ve kalemle hesaplarız.

## Üreteçler ve bağıntılar

::: proposition prop:fcls-generators (Sınıf grubunun üreteçleri) {lean="none: the generators and the relations of the class group from the primes of small norm need the factorization of small ideals and a reduction of the lattice of relations, which Mathlib does not have"}
$\mathfrak{p}_1, \dots, \mathfrak{p}_k$, $K$'nin normu en çok $M_K$ olan asalları olsun.

1. $[\mathfrak{p}_1], \dots, [\mathfrak{p}_k]$ sınıfları $\operatorname{Cl}(K)$'yi üretir.
2. $e_1, \dots, e_k$ tam sayıları için ancak ve ancak bir $\alpha \in K^\times$ için $\mathfrak{p}_1^{e_1}\cdots\mathfrak{p}_k^{e_k} = (\alpha)$ ise $[\mathfrak{p}_1]^{e_1}\cdots[\mathfrak{p}_k]^{e_k} = 1$ olur.
:::

@exr:fcls-generators alıştırması ispatı ister. Koşul, altındaki asal sayı üzerine değil, asalın normu üzerinedir. $p \leq M_K$ ise ama $p$'nin üstündeki $\mathfrak{p}$ asalının normu $p^f > M_K$ ise $\mathfrak{p}$'yi dışarıda bırakabiliriz. @fig:fcls-bound, bu kısmın yedi cismi için geriye kalan asalları gösterir.

::: figure fig:fcls-bound {fig=t2-fcls-bound width=0.8}
Yedi cisim için, normu en çok $M_K$ olan asallar. Her satırdaki düşey işaret $M_K$ sınırıdır ve her nokta, normunun yerine konmuş bir asaldır. Üst üste iki nokta, eşlenik olan iki asaldır. $\mathbb{Q}(\zeta_7)$ için sınırın altında hiçbir asal yoktur.
:::

Demek ki bir sınıf grubu iki yarıda hesaplanır.

- **Üst yarı.** $p \leq M_K$ asal sayıları için $p\mathcal{O}_K$'yi @thm:ramk-kummer-dedekind ile çarpanlarına ayırın ve normu en çok $M_K$ olan asalları listeleyin. Sonra, normunun yalnızca küçük asal çarpanları olan elemanlar arayın. Bunların her biri bir bağıntı verir. Bağıntılar grubu üstten sınırlar.
- **Alt yarı.** Asalların belirli çarpımlarının esas olmadığını gösterin. $\mathfrak{a} = (\alpha)$ ise $\operatorname{N}(\alpha) = \pm\operatorname{N}\mathfrak{a}$ olur (@prop:idfn-norm-principal). Demek ki bu norm denkleminin $\mathcal{O}_K$'de çözümü yoksa $\mathfrak{a}$ esas değildir.

Her iki yarı da gereklidir. Birincisi tek başına, bir grubun aşikâr olmadığını hiçbir zaman göstermez.

## Sanal kuadratik cisimler

@ex:fcls-minus-5 örneği $\mathbb{Q}(\sqrt{-5})$ cismini ele aldı: tek bir asal, $\mathfrak{p}_2^2 = (2)$ bağıntısı ve çözümü olmayan $a^2 + 5b^2 = 2$ denklemi. Sıradaki cismin, içinde yarım tam sayılar bulunan elemanları vardır.

::: example ex:fcls-minus-23 ($\mathbb{Q}(\sqrt{-23})$ cisminin sınıf sayısı $3$'tür)
$\omega = \frac12(1 + \sqrt{-23})$ olsun; dolayısıyla $\mathcal{O}_K = \mathbb{Z}[\omega]$ ve $\omega^2 - \omega + 6 = 0$ olur. Norm $\operatorname{N}(x + y\omega) = x^2 + xy + 6y^2$'dir ve $M_K = \frac2\pi\sqrt{23} = 3.053\ldots$'dir. $t^2 - t + 6$ polinomu $2$ modülünde ve $3$ modülünde $t(t - 1)$'dir. Demek ki $2$ ve $3$ parçalanır ve normu en çok $3$ olan asallar şunlardır:
$$ \mathfrak{p}_2 = (2, \omega), \quad \mathfrak{p}_2' = (2, 1 - \omega), \quad \mathfrak{p}_3 = (3, \omega), \quad \mathfrak{p}_3' = (3, 1 - \omega) . $$

*Bağıntılar.* $\mathfrak{p}_2\mathfrak{p}_2' = (2)$ ve $\mathfrak{p}_3\mathfrak{p}_3' = (3)$ çarpımları esastır. $\omega$ sayısının normu $6$'dır ve bu sayı hem $\mathfrak{p}_2$'de hem $\mathfrak{p}_3$'tedir, dolayısıyla $(\omega) = \mathfrak{p}_2\mathfrak{p}_3$ olur. $c = [\mathfrak{p}_2]$ ile $[\mathfrak{p}_2'] = [\mathfrak{p}_3] = c^{-1}$ ve $[\mathfrak{p}_3'] = c$ elde ederiz. Demek ki $c$ grubu üretir. $1 + \omega$ sayısının normu $8$'dir. $2$'ye bölünmez, dolayısıyla ideali $\mathfrak{p}_2\mathfrak{p}_2'$'nün bir katı değildir ve iki asaldan birinin üçüncü kuvvetidir. $1 + \omega = 2 - (1 - \omega)$ sayısı $\mathfrak{p}_2'$'nde olduğundan $(1 + \omega) = \mathfrak{p}_2'^3$ olur. Demek ki $c^3 = 1$'dir.

*Mertebe daha küçük değildir.* $\mathfrak{p}_2 = (x + y\omega)$ ise $x^2 + xy + 6y^2 = 2$ olur. Bunun dört katı $(2x + y)^2 + 23y^2 = 8$'dir, dolayısıyla $y = 0$ ve $4x^2 = 8$ olur, bu ise imkânsızdır. Demek ki $c \neq 1$'dir ve $\operatorname{Cl}(K)$, mertebesi $3$ olan devirli bir gruptur.
:::

$x^2 + xy + 6y^2 = 2$ denklemi cismin bütün tam sayılarını, koordinatları yarım tam sayı olanları da kapsar. $a^2 + 23b^2 = 2$ denklemi ise yalnızca $\mathbb{Z}[\sqrt{-23}]$'ü kapsar ve $\mathcal{O}_K$ hakkında hiçbir şey ispatlamaz. Üç sınıfın geometrik bir anlamı da vardır; @fig:fcls-minus-23 bunu gösterir.

::: figure fig:fcls-minus-23 {fig=t2-fcls-minus-23 width=0.9}
$\mathbb{Q}(\sqrt{-23})$'ün üç sınıfı, kafes biçimleri olarak: karmaşık düzlemde, alanları aynı olan hücrelerle çizilmiş $\mathcal{O}_K$, $\mathfrak{p}_2$ ve $\mathfrak{p}_2'$ idealleri. Aynı sınıftaki iki ideal, bir dönme ve bir ölçek değişikliği farkıyla aynı biçimdedir. $\mathfrak{p}_2$ ile $\mathfrak{p}_2'$'nün biçimleri birbirinin ayna görüntüsüdür.
:::

Bir $\lambda$ sayısıyla çarpma düzlemi döndürür ve uzatır. Demek ki aynı sınıftaki idealler aynı biçimdeki kafeslerdir ve üç biçim vardır.

::: example ex:fcls-minus-14 ($\mathbb{Q}(\sqrt{-14})$ cisminin sınıf grubu, mertebesi $4$ olan devirli bir gruptur)
Burada $\mathcal{O}_K = \mathbb{Z}[\sqrt{-14}]$, $d_K = -56$ ve $M_K = 4.764\ldots$'tür. $2$ asalı dallanır: $\mathfrak{p}_2 = (2, \sqrt{-14})$ ile $(2) = \mathfrak{p}_2^2$ olur. $-14 \equiv 1 \pmod 3$ olduğundan $3$ asalı $\mathfrak{p}_3 = (3, 1 + \sqrt{-14})$ ve $\mathfrak{p}_3' = (3, 1 - \sqrt{-14})$ asallarına parçalanır. Normu en çok $4$ olan başka asal yoktur.

*Bağıntılar.* $2 + \sqrt{-14}$ sayısının normu $18 = 2 \cdot 3^2$'dir. $3$'e bölünmez ve $2 + \sqrt{-14} = 3 - (1 - \sqrt{-14})$ sayısı $\mathfrak{p}_3'$'ndedir. Demek ki $(2 + \sqrt{-14}) = \mathfrak{p}_2\mathfrak{p}_3'^2$ olur. $c = [\mathfrak{p}_3]$ ile bu, $[\mathfrak{p}_2] = c^2$ verir. Demek ki $c$ grubu üretir ve $c^4 = [\mathfrak{p}_2]^2 = 1$'dir.

*Mertebe daha küçük değildir.* $x^2 + 14y^2 = 2$ denkleminin çözümü yoktur, dolayısıyla $\mathfrak{p}_2$ esas değildir ve $c^2 \neq 1$'dir. $4$'ün, $2$'yi bölmeyen bir böleni $4$'tür. Demek ki $\operatorname{Cl}(K)$, mertebesi $4$ olan devirli bir gruptur.
:::

$\mathfrak{p}_3$'ün dördüncü kuvvetinin üreteci, normu $81$ olan $5 + 2\sqrt{-14}$'tür (@exr:idfn-minus-14). @fig:fcls-minus-14 içinde $\mathfrak{p}_3$'ün kuvvetleri bir döngüyü dolaşır.

::: figure fig:fcls-minus-14 {fig=t2-fcls-minus-14 width=0.65}
$\mathbb{Q}(\sqrt{-14})$'ün sınıf grubu, uzunluğu $4$ olan bir döngü olarak. Her ok $c = [\mathfrak{p}_3]$ ile bir çarpmadır. Her sınıfın yanında $\mathfrak{p}_3$'ün o sınıfta bulunan kuvvetleri ve o sınıfta bulunan küçük asallar yazılıdır; burada $\mathfrak{p}_5 = (5, 1 + \sqrt{-14})$'tür.
:::

::: example ex:fcls-minus-30 ($\mathbb{Q}(\sqrt{-30})$'un sınıf grubu $\mathbb{Z}/2 \times \mathbb{Z}/2$'dir)
Burada $\mathcal{O}_K = \mathbb{Z}[\sqrt{-30}]$, $d_K = -120$ ve $M_K = 6.973\ldots$'tür. $2$, $3$ ve $5$ asalları $d_K$'yi böler, dolayısıyla dallanırlar ve normu en çok $6$ olan asallar, $\mathfrak{p}_p = (p, \sqrt{-30})$ olmak üzere $\mathfrak{p}_2$, $\mathfrak{p}_3$ ve $\mathfrak{p}_5$'tir.

*Bağıntılar.* Kareler $(2)$, $(3)$ ve $(5)$'tir. $\sqrt{-30}$ sayısının normu $30$'dur ve bu sayı üç asalın hepsindedir, dolayısıyla $(\sqrt{-30}) = \mathfrak{p}_2\mathfrak{p}_3\mathfrak{p}_5$ olur. Demek ki $[\mathfrak{p}_5] = [\mathfrak{p}_2][\mathfrak{p}_3]$'tür ve grup $1$, $[\mathfrak{p}_2]$, $[\mathfrak{p}_3]$ ve $[\mathfrak{p}_2\mathfrak{p}_3]$'ten oluşur.

*Mertebe daha küçük değildir.* $x^2 + 30y^2$ formunun $30$'un altındaki değerleri yalnızca $0, 1, 4, 9, 16, 25$ kareleridir. Demek ki $2$, $3$ ve $6$ değerlerini almaz ve $\mathfrak{p}_2$, $\mathfrak{p}_3$ ve $\mathfrak{p}_2\mathfrak{p}_3$ idealleri esas değildir. Dört sınıf birbirinden farklıdır ve her birinin karesi $1$'e eşittir.
:::

Demek ki $\mathbb{Q}(\sqrt{-14})$ ile $\mathbb{Q}(\sqrt{-30})$'un sınıf sayıları aynı, sınıf grupları farklıdır.

## Bir gerçek kuadratik cisim

Gerçek bir cisimde $x^2 - dy^2 = m$ norm denklemi daha zordur, çünkü sol tarafı büyük $x$ ve $y$ için hem pozitif hem negatif değerler alır. Değişkenler üzerindeki bir sınır artık kendiliğinden gelmez. Çoğu zaman bir denklik yardım eder.

::: example ex:fcls-sqrt-10 ($\mathbb{Q}(\sqrt{10})$ cisminin sınıf sayısı $2$'dir)
Burada $\mathcal{O}_K = \mathbb{Z}[\sqrt{10}]$, $d_K = 40$ ve $M_K = \frac12\sqrt{40} = 3.162\ldots$'dir. $2$ asalı, $\mathfrak{p}_2 = (2, \sqrt{10})$ ile, dallanır. $3$ asalı $\mathfrak{p}_3 = (3, 1 + \sqrt{10})$ ve $\mathfrak{p}_3' = (3, 1 - \sqrt{10})$ asallarına parçalanır.

*Bağıntılar.* $\mathfrak{p}_2^2 = (2)$ ve $\mathfrak{p}_3\mathfrak{p}_3' = (3)$'tür. $4 + \sqrt{10} = 3 + (1 + \sqrt{10})$ sayısının normu $6$'dır ve bu sayı hem $\mathfrak{p}_2$'de hem $\mathfrak{p}_3$'tedir, dolayısıyla $(4 + \sqrt{10}) = \mathfrak{p}_2\mathfrak{p}_3$ olur. Bütün sınıflar $1$ ya da $[\mathfrak{p}_2]$'dir ve $[\mathfrak{p}_2]^2 = 1$'dir.

*Mertebe daha küçük değildir.* $\mathfrak{p}_2$'nin bir $x + y\sqrt{10}$ üreteci $x^2 - 10y^2 = \pm2$'yi sağlar. İşaret serbesttir, çünkü bir idealin normu pozitiftir, bir üretecin normunun ise pozitif olması gerekmez. $5$ modülünde bu, $x^2 \equiv \pm2$ verir. Ama $5$ modülündeki kareler $0$, $1$ ve $4$'tür. Demek ki $\mathfrak{p}_2$ esas değildir ve $h_K = 2$'dir.
:::

## Derecesi daha yüksek iki cisim

::: example ex:fcls-cbrt-7 ($\mathbb{Q}(\sqrt[3]{7})$ cisminin sınıf sayısı $3$'tür)
$\theta = \sqrt[3]{7}$ olsun. $7 \not\equiv 1, 8 \pmod 9$ olduğundan tam sayılar halkası $\mathbb{Z}[\theta]$'dır ve $d_K = -27 \cdot 49 = -1323$'tür (@prop:nrmd-pure-cubic). Demek ki şu geçerlidir:
$$ M_K = \frac4\pi \cdot \frac{6}{27}\sqrt{1323} = 10.29\ldots . $$
$x^3 - 7$'yi, @exr:ramk-cbrt7 alıştırmasındaki gibi, $2$, $3$, $5$ ve $7$ modülünde çarpanlarına ayırırız:

- $(2) = \mathfrak{p}_2\mathfrak{p}_4$; burada $\mathfrak{p}_2 = (2, \theta + 1)$'in normu $2$, $\mathfrak{p}_4 = (2, \theta^2 + \theta + 1)$'in normu $4$'tür;
- $(3) = \mathfrak{p}_3^3$; burada $\mathfrak{p}_3 = (3, \theta - 1)$'in normu $3$'tür;
- $(5) = \mathfrak{p}_5\mathfrak{p}_{25}$; burada $\mathfrak{p}_5 = (5, \theta - 3)$'ün normu $5$'tir ve $\mathfrak{p}_{25}$, normu $25$ olan bir asaldır;
- $(7) = (\theta)^3$; burada $(\theta)$'nın normu $7$'dir.

$\mathfrak{p}_{25}$'in normu sınırdan büyüktür, dolayısıyla onu dışarıda bırakırız. $(\theta)$ asalı esastır. Üreteçler $\mathfrak{p}_2$, $\mathfrak{p}_3$, $\mathfrak{p}_4$ ve $\mathfrak{p}_5$'in sınıflarıdır.

*Bağıntılar.* $a + b\theta + c\theta^2$'nin normu şudur:
$$ \operatorname{N}(a + b\theta + c\theta^2) = a^3 + 7b^3 + 49c^3 - 21abc . $$ {#eq:fcls-norm-cbrt-7}
Demek ki $-1 + \theta$, $1 + \theta$ ve $2 + \theta$ sayılarının normları $6$, $8$ ve $15$'tir.

- $(-1 + \theta) = \mathfrak{p}_2\mathfrak{p}_3$'tür, çünkü normları $2$ ve $3$ olan asallar yalnızca bunlardır.
- $(1 + \theta) = \mathfrak{p}_2^3$'tür. Gerçekten, $1 + \theta$ sayısı $\mathfrak{p}_2$'dedir. $\mathfrak{p}_4$'te de olsaydı $2$'nin bir katı olurdu, ama değildir. Demek ki $\mathfrak{p}_2$ biricik asal çarpandır.
- $(2 + \theta) = \mathfrak{p}_3\mathfrak{p}_5$'tir, çünkü normları $3$ ve $5$ olan asallar yalnızca bunlardır.

$c = [\mathfrak{p}_2]$ ile $c^3 = 1$ ve $[\mathfrak{p}_3] = c^{-1}$, sonra $(2)$'den $[\mathfrak{p}_4] = c^{-1}$ ve $[\mathfrak{p}_5] = [\mathfrak{p}_3]^{-1} = c$ elde ederiz. Demek ki $c$ grubu üretir.

*Mertebe daha küçük değildir.* @eq:fcls-norm-cbrt-7 gereğince bir elemanın normu $7$ modülünde $a^3$'e denktir. $7$ modülündeki küpler $0$, $1$ ve $-1$'dir. Demek ki hiçbir elemanın normu $2$ ya da $-2$ değildir ve $\mathfrak{p}_2$ esas değildir. Demek ki $\operatorname{Cl}(K)$, mertebesi $3$ olan devirli bir gruptur (@fig:fcls-cubic).
:::

::: figure fig:fcls-cubic {fig=t2-fcls-cubic width=0.8}
$\mathbb{Q}(\sqrt[3]{7})$'de $2$, $3$, $5$ ve $7$'nin üstündeki asallar, $1$, $c$ ve $c^2$ sınıflarına göre sıralanmış olarak. Her satır bir asal sayıdır ve satırın katlılıklarla alınan çarpımı sınıf grubunda $1$'dir. Normu $25$ olan asalın sınıfı, normu sınırın üstünde olduğu hâlde, satırından çıkar.
:::

::: example ex:fcls-zeta-7 ($\mathbb{Q}(\zeta_7)$ cisminin sınıf sayısı $1$'dir)
Derece $6$'dır, üç karmaşık gömme çifti vardır ve $\lvert d_K \rvert = 7^5 = 16\,807$'dir (@ex:nrmd-cyclotomic). Demek ki $M_K = (\frac4\pi)^3\frac{720}{46\,656}\sqrt{16\,807} = 4.129\ldots$'dur. $\mathfrak{p}$, $p \neq 7$'nin üstünde, kalan sınıfı derecesi $f$ olan bir asal olsun. $x^7 - 1$ polinomunun $p$ modülünde çift katlı kökü yoktur, dolayısıyla $p^f$ elemanlı $\mathcal{O}_K/\mathfrak{p}$ cisminde $\zeta_7$'nin mertebesi hâlâ $7$'dir. Buradan $7$, $p^f - 1$'i böler ve $f$, $p = 2$ için $3$'ün, $p = 3$ için $6$'nın bir katıdır. Demek ki $2$'nin üstündeki asalların normu en az $8$, $3$'ün üstündeki asalların normu ise en az $3^6 = 729$'dur. (@thm:ramk-cyclotomic daha fazlasını söyler: $f$, $p$'nin $7$ modülündeki mertebesidir.) $K$'nin hiçbir asalının normu en çok $4$ değildir. Sınıf grubu boş kümeyle üretilir ve $h_K = 1$'dir.
:::

Aşağıdaki tablo yedi cismi bir araya getirir. Son sütun, grubun daha küçük olmadığını gösteren denklemi ya da denkliği verir.

| Cisim | $M_K$ | $p\mathcal{O}_K$ dışındaki bağıntılar | Grup | Neden daha küçük değil |
| --- | --- | --- | --- | --- |
| $\mathbb{Q}(\sqrt{-5})$ | $2.847$ | yok | $\mathbb{Z}/2$ | $a^2 + 5b^2 \neq 2$ |
| $\mathbb{Q}(\sqrt{-23})$ | $3.053$ | $\omega$, $1 + \omega$ | $\mathbb{Z}/3$ | $x^2 + xy + 6y^2 \neq 2$ |
| $\mathbb{Q}(\sqrt{10})$ | $3.162$ | $4 + \sqrt{10}$ | $\mathbb{Z}/2$ | $x^2 \not\equiv \pm2 \pmod 5$ |
| $\mathbb{Q}(\sqrt{-14})$ | $4.764$ | $2 + \sqrt{-14}$ | $\mathbb{Z}/4$ | $x^2 + 14y^2 \neq 2$ |
| $\mathbb{Q}(\sqrt{-30})$ | $6.973$ | $\sqrt{-30}$ | $\mathbb{Z}/2 \times \mathbb{Z}/2$ | $x^2 + 30y^2 \neq 2, 3, 6$ |
| $\mathbb{Q}(\sqrt[3]{7})$ | $10.291$ | $-1 + \theta$, $1 + \theta$, $2 + \theta$ | $\mathbb{Z}/3$ | $a^3 \not\equiv \pm2 \pmod 7$ |
| $\mathbb{Q}(\zeta_7)$ | $4.129$ | yok | aşikâr | gösterecek bir şey yok |

::: check chk:fcls-by-hand
1. $\mathbb{Q}(\sqrt{-23})$'te $\mathfrak{p}_2$ ve $\mathfrak{p}_2'$ asallarından hangisi $\omega + 2$'yi içerir? $(2 + \omega)$'nın çarpanlamasını bulun ve onu sınıflarla karşılaştırarak kontrol edin.
2. $\mathbb{Q}(\sqrt{10})$'da $1 + \sqrt{10}$ sayısının normu $-9$'dur. İdealini çarpanlarına ayırın.
3. $\mathbb{Q}(\sqrt[3]{7})$'de, $5$'in üstündeki, normu $25$ olan asalın sınıfını bulun.
:::
