---
title: Güçlü polinom zamanlı bir algoritma
source: content/C7-combinatorial-optimization/04-flows-cuts/06-fcut-mean-cycle.md
source_hash: "ecfae701"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@thm:fcut-optimality gereğince bir akış ancak ve ancak artık ağında negatif döngü yoksa en ucuzdur. Demek ki bir satırlık bir algoritma şudur: *bir negatif döngü olduğu sürece, onun boyunca olabildiğince çok gönderin.* Her tur akışı ucuzlatır. Tam sayı verilerde durur. Ama kaç tur gerektirir?

@fig:flw-slow içindeki ağa $t$'den $s$'ye giden, maliyeti $-1$ ve kapasitesi $2C$ olan bir yay ekleyin, öbür bütün yaylara 0 maliyetini verin. Döngülerin kötü bir seçimi, D12'deki gibi $2C$ tur gerektirir. Goldberg ve Tarjan bir tek iyi kuralın yettiğini buldu: *ortalama maliyeti en küçük olan bir döngü alın.*

## Elle iki tur

Dört köşe üzerindeki bir dolaşım $f = 0$ ile başlar.

| yay | $1 \to 2$ | $2 \to 3$ | $3 \to 1$ | $3 \to 4$ | $4 \to 1$ |
| --- | --- | --- | --- | --- | --- |
| kapasite | 3 | 3 | 2 | 2 | 2 |
| maliyet | 1 | $-3$ | 0 | $-2$ | 1 |

İki döngü vardır. 1, 2, 3 döngüsünün maliyeti $-2$, ortalaması $-\frac23$'tür. 1, 2, 3, 4 döngüsünün maliyeti $-3$, ortalaması $-\frac34$'tür. İkinci ortalama daha küçüktür, dolayısıyla onun boyunca 2 birim göndeririz ve o zaman $3 \to 4$ ve $4 \to 1$ dolar. Şimdi 1, 2, 3 boyunca hâlâ 1 birim sığar. Ondan sonra $1 \to 2$ ve $2 \to 3$ doludur. Akış $3, 3, 1, 2, 2$'dir ve maliyeti $2 \cdot (-3) + 1 \cdot (-2) = -8$'dir.

Artık ağda şimdi beş yayın hepsinin ters yayları ve ileri yönde, 1 birimlik boşluğuyla $3 \to 1$ vardır. En az üç yaylı döngüleri, maliyeti 2 olan 1, 3, 2, maliyeti 3 olan 1, 4, 3, 2 ve maliyeti 1 olan 1, 4, 3 döngüleridir. Bir yay ile kendi ters yayı, maliyeti 0 olan bir döngü oluşturur. Hiçbir döngü negatif değildir, dolayısıyla akış en ucuzdur.

## Teorem

*En küçük ortalamalı döngü giderme* yöntemi herhangi bir $f$ olurlu akışıyla başlar. $D_f$'de bir negatif döngü olduğu sürece, $D_f$'nin bir $C$ [[minimum-mean-cycle|en küçük ortalamalı döngü]]sünü alır ve $C$ boyunca olabildiğince çok gönderir.

::: theorem thm:fcut-mean-cycle (Goldberg ve Tarjan) {lean="none: Mathlib has no network flows; checked by the Go tests"}
$D$'nin $n$ köşesi ve $m$ yayı, $0 \le u \le \infty$ kapasiteleri ve $c$ gerçek maliyetleri olsun. $D$'de sonsuz kapasiteli yaylardan oluşan negatif döngü olmasın. O zaman en küçük ortalamalı döngü giderme, her olurlu akıştan başlayarak, en çok $m^2 \lceil n \ln(2n) \rceil = O(n m^2 \log n)$ tur sonra bir en küçük maliyetli akışla durur.
:::

Sınır, sayıların büyüklüğüne bağlı değildir. İspat, bir akışın en iyisinden ne kadar uzak olduğunu ölçer. Bir $f$ olurlu akışı için $\varepsilon(f)$, şu koşulu sağlayan bir $\pi$ fonksiyonunun bulunduğu en küçük $\varepsilon \ge 0$ sayısı olsun:
$$ c_\pi(e) \ge -\varepsilon \quad \text{her } e \text{ yayı için; artık ağ: } D_f . $$ {#eq:fcut-epsilon}
@thm:fcut-optimality gereğince $f$ ancak ve ancak $\varepsilon(f) = 0$ ise en ucuzdur. $D_f$'de bir negatif döngü varsa $\mu < 0$ en küçük ortalama olsun. @eq:spst-mean-dual gereğince $\varepsilon(f) = -\mu$'dür. Örnekte $\varepsilon$ önce $\frac34$, sonra $\frac23$, sonra 0'dır.

::: proof
Her tur olanaklıdır: bir negatif döngüde boşluğu sonlu olan bir yay vardır, çünkü ters yayların boşluğu sonludur ve $D$'de sonsuz kapasiteli yaylardan oluşan negatif döngü yoktur.

*Adım 1: $\varepsilon$ hiçbir zaman büyümez.* $C$ bir turun döngüsü, $\varepsilon = \varepsilon(f)$ olsun ve $\pi$, @eq:fcut-epsilon koşulunu sağlasın. $c$'nin $C$ üzerindeki ortalaması $-\varepsilon$'dur, $c_\pi$'nin ortalaması da öyle. $C$'nin hiçbir yayı için $c_\pi(e) < -\varepsilon$ değildir, dolayısıyla $C$'nin bütün yayları için tam olarak $c_\pi(e) = -\varepsilon$'dur. Artık ağın yeni yayları, $C$'nin yaylarının ters yaylarıdır ve indirgenmiş maliyetleri $+\varepsilon$'dur. Demek ki turdan sonra @eq:fcut-epsilon aynı $\pi$ ve $\varepsilon$ ile geçerlidir.

*Adım 2: $m$ turda $\varepsilon$, $1 - \frac1n$ çarpanıyla ya da daha iyisiyle küçülür ya da algoritma durur.* $\varepsilon_0$ bu turlardan önceki değer olsun ve onun için bir $\pi$ sabitleyin. Seçilen döngülerin bütün yayları için $c_\pi(e) < 0$ olduğu sürece, artık ağın bütün yeni yaylarının indirgenmiş maliyeti pozitiftir ve boşluğu en küçük olan yay yok olur. Demek ki böyle her tur, artık ağın $c_\pi(e) < 0$ olan yaylarının sayısını azaltır. Başta bu sayı en çok $m$'dir, çünkü $a$ ve $\bar a$'nın indirgenmiş maliyetleri zıttır. $m$ turun hepsi bu türdense, artık ağda indirgenmiş maliyeti negatif olan yay kalmaz ve akış en ucuzdur. Aksi hâlde, $C$ döngüsünde $c_\pi(e) \ge 0$ olan bir yay bulunan ilk tura bakın. O ana kadar artık ağın bütün yayları için $c_\pi(e) \ge -\varepsilon_0$'dır. Döngünün $\lvert C \rvert \le n$ yayı vardır, dolayısıyla ortalaması en az şu kadardır:
$$ \frac{(\lvert C \rvert - 1)(-\varepsilon_0)}{\lvert C \rvert} \ge -\Bigl(1 - \frac1n\Bigr) \varepsilon_0 . $$
Demek ki $\varepsilon$ bu turdan önce, 1. adım gereğince daha sonra da, en çok $(1 - \frac1n) \varepsilon_0$'dır.

*Adım 3: indirgenmiş maliyetinin mutlak değeri büyük olan bir yay sabitlenir.* $f'$, çalışmanın $\varepsilon' = \varepsilon(f') > 0$ olan bir akışı olsun ve $\pi'$, $f'$ ve $\varepsilon'$ için @eq:fcut-epsilon koşulunu sağlasın. $e$, $c_{\pi'}(e) \le -2n\varepsilon'$ olan bir ileri ya da ters yay olsun. $e$'nin yayı üzerindeki akışın $f'$'de ve daha sonraki bütün $f''$ akışlarında aynı olduğunu iddia ediyoruz. Önce, $e$, $D_{f'}$'de değildir, çünkü indirgenmiş maliyeti $-\varepsilon'$'den küçüktür. Demek ki üzerindeki akış değişirse, $f'$ ve $f''$ için @lem:fcut-difference gereğince $D_{f'}$'de $e$'nin tersini içeren bir $C$ döngüsü vardır. Bu yayın indirgenmiş maliyeti en az $2n\varepsilon'$'dür ve $C$'nin en çok $n - 1$ olan öbür yaylarınınki en az $-\varepsilon'$'dür. Demek ki $c(C) \ge 2n\varepsilon' - (n - 1)\varepsilon' > n\varepsilon'$. $f'$'den $f''$'ye değişim, $C$ boyunca pozitif bir miktar gönderir. Demek ki $D_{f''}$'de $C$'nin bütün yayları geriye doğru kullanılabilir. Öbür yöndeki döngünün en çok $n$ yayı vardır ve maliyeti $-n\varepsilon'$'nün altındadır. Ortalaması $-\varepsilon'$'nün altındadır, dolayısıyla $\varepsilon(f'') > \varepsilon'$ olur. Bu, 1. adımla çelişir.

*Adım 4: sayma.* $K = m \lceil n \ln(2n) \rceil$ olsun. 2\. adım gereğince $K$ turda $\varepsilon$ en az şu çarpanla küçülür:
$$ \Bigl(1 - \frac1n\Bigr)^{n \ln(2n)} \le e^{-\ln(2n)} = \frac{1}{2n} , $$
Bu, algoritma daha önce durmuyorsa geçerlidir. Çalışmayı $K$ turluk bloklara bölün. $f$ bir bloğun başındaki akış, $C$ bloğun ilk döngüsü, $f'$ de bloğun sonundaki akış olsun; $\varepsilon' > 0$ ve $\pi'$ 3. adımdaki gibi olsun. $c_{\pi'}$'nün $C$ üzerindeki ortalaması $-\varepsilon(f) \le -2n\varepsilon'$'dür. Demek ki $C$'nin bir $e$ yayı için $c_{\pi'}(e) \le -2n\varepsilon'$ olur. 3\. adım gereğince onun akışı bloğun sonundan itibaren sabittir. Bloktan önce sabit değildi, çünkü ilk tur onu değiştirdi. Demek ki her blok yeni bir yayı sabitler. $m$ bloktan sonra bütün yaylar sabittir. Ama bir tur bazı yayları değiştirir. Demek ki çalışma en çok $mK$ tur sonra biter. Sonda negatif döngü yoktur ve akış en ucuzdur.
:::

Bir tur, bir döngünün en küçük ortalamasını gerektirir. Öbür her köşeye bir yayı olan yeni bir köşeyle, @thm:spst-karp gereğince bu, her köşenin bir yayı varsa $O(nm)$ adım sürer. Demek ki algoritma bütün gerçek maliyetler ve kapasiteler için $O(n^2 m^3 \log n)$ toplama, karşılaştırma ve bölme gerektirir. Rasyonel verilerde bütün akışlar bir kesrin katlarıdır, dolayısıyla sayılar kısa kalır. Algoritma @def:gopt-strongly-polynomial anlamında [[strongly-polynomial-algorithm|güçlü polinom zamanlı]]dır. Bu türden ilk algoritma Tardos'undur [@tardos1985].

Bundan hemen iki sonuç çıkar.

- *Tam değerli akışlar.* Kapasiteler ve arzlar tam sayıysa, tam değerli bir olurlu akışla başlayın. Bütün turlar tam sayı miktarlar gönderir. Demek ki maliyetler tam sayı olmasa da, tam değerli bir en ucuz akış vardır.
- *Negatif maliyetler sorun değildir.* Algoritma, @alg:fcut-successive gibi başta bir olurlu potansiyel istemez. Sonda bir tane bulur.

::: pitfall pit:fcut-cheapest-cycle (En küçük ortalama, en küçük maliyet değildir)
Maliyeti en küçük olan döngü de doğal bir seçimdir. Ama onu bulmak NP-zordur: bütün maliyetler $-1$ ise o bir en uzun döngüdür. En küçük ortalama kolay bulunur ve ispat için doğru ölçüdür.
:::

::: check chk:fcut-mean-cycle
1. Dört köşeli örnekte $3 \to 4$'ün maliyeti $-2$ yerine $-1$ oluyor. Şimdi hangi döngü önce gelir ve sondaki maliyet nedir?
2. $D_f$'nin $2m$ yayı olabildiği hâlde, artık ağın $c_\pi(e) < 0$ olan yaylarının sayısı neden en çok $m$'dir?
3. Bütün maliyetler 1000 ile çarpılıyor. Çalışma ve $\varepsilon$ nasıl değişir?
:::
