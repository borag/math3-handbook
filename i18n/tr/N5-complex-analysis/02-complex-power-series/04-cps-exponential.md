---
title: Karmaşık üstel fonksiyon
source: content/N5-complex-analysis/02-complex-power-series/04-cps-exponential.md
source_hash: "d2e6907b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

N1, [[exponential-function|üstel fonksiyonu]] gerçek sayı doğrusu üzerinde serisiyle tanımladı (@def:exp). Serinin yakınsaklık yarıçapı sonsuzdur, bu yüzden seri her karmaşık sayı için de yakınsar.

::: definition def:cps-exp (Karmaşık üstel fonksiyon)
Şu eşitlikle tanımlanan $\exp \colon \mathbb{C} \to \mathbb{C}$ fonksiyonuna **karmaşık üstel fonksiyon** (complex exponential function) denir:
$$ \exp z = e^z = \sum_{n=0}^{\infty} \frac{z^n}{n!} = 1 + z + \frac{z^2}{2} + \frac{z^3}{6} + \cdots . $$ {#eq:cps-exp-series}
:::

::: lean def:cps-exp
:::

Gerçek sayı doğrusu üzerinde karmaşık üstel fonksiyon gerçek olanla aynıdır. @thm:cps-holomorphic gereğince $\mathbb{C}$ üzerinde holomorftur ve türev serisi serinin kendisidir:
$$ \frac{d}{dz} e^z = \sum_{n=1}^{\infty} \frac{n z^{n-1}}{n!} = \sum_{m=0}^{\infty} \frac{z^m}{m!} = e^z . $$
Katsayılar gerçektir, bu yüzden bir kısmi toplamın $z$'deki değerinin eşleniği, kısmi toplamın $\bar z$'deki değeridir ve $\overline{e^z} = e^{\bar z}$ olur.

## Toplama kuralı

::: theorem thm:cps-exp-add (Toplama kuralı)
Her karmaşık $z$ ve $w$ için $e^{z + w} = e^z e^w$ olur. Özel olarak $e^z \ne 0$ ve $e^{-z} = 1/e^z$ olur.
:::

::: proof
İki seri de mutlak yakınsaktır, bu yüzden Cauchy çarpımları $e^z e^w$'ye yakınsar (@thm:cauchy-product). Çarpımın $n$. dereceden terimi, binom formülüyle şöyledir:
$$ \sum_{k=0}^{n} \frac{z^k}{k!} \cdot \frac{w^{n-k}}{(n - k)!} = \frac{1}{n!} \sum_{k=0}^{n} \binom{n}{k} z^k w^{n-k} = \frac{(z + w)^n}{n!} . $$
Demek ki Cauchy çarpımı $e^{z+w}$'nin serisidir. $w = -z$ için $e^z e^{-z} = e^0 = 1$ buluruz. Böylece $e^z \ne 0$ ve $e^{-z} = 1/e^z$ olur.
:::

::: lean thm:cps-exp-add
:::

@exr:cps-exp-unique, türevlerle ikinci bir ispat verir.

## Euler formülü

Sanal bir sayının üsteli, [[sine|sinüs]] ve [[cosine|kosinüs]] serilerini birleştirir (@def:sin, @def:cos).

::: proposition prop:cps-euler-formula (Euler formülü)
Gerçek $y$ için $e^{iy} = \cos y + i \sin y$ olur. Gerçek $x$ ve $y$ ile $z = x + iy$ için
$$ e^{x + iy} = e^x (\cos y + i \sin y) . $$ {#eq:cps-euler}
Böylece $|e^z| = e^{\operatorname{Re} z}$ olur ve $\operatorname{Im} z$, $e^z$'nin bir argümanıdır.
:::

::: proof
$i$'nin kuvvetleri $i^{2k} = (-1)^k$ ve $i^{2k+1} = (-1)^k i$ olur. $e^{iy}$ serisi mutlak yakınsaktır, bu yüzden onu çift ve tek dereceli terimlere ayırabiliriz (@prop:ser-rearrange-absolute):
$$ e^{iy} = \sum_{k=0}^{\infty} \frac{(-1)^k y^{2k}}{(2k)!} + i \sum_{k=0}^{\infty} \frac{(-1)^k y^{2k+1}}{(2k + 1)!} = \cos y + i \sin y . $$
Sonra @eq:cps-euler, @thm:cps-exp-add teoreminden çıkar. $\cos^2 y + \sin^2 y = 1$ olduğundan (@prop:sin-sq-add-cos-sq) $|e^{iy}| = 1$ ve $|e^{x+iy}| = e^x$ buluruz.
:::

::: lean prop:cps-euler-formula
:::

Böylece her $w \ne 0$ için, $w$'nin bir argümanı $\theta$ olmak üzere $w = |w| e^{i\theta}$ olur ve $e^{i\pi} = -1$ olur.

@fig:cps-exp-grid, $e^z$'nin doğrulara ne yaptığını gösteriyor. Yatay bir $y = b$ doğrusu, $0$'dan çıkan ve $b$ açısını yapan ışına gider. Düşey bir $x = a$ doğrusu, yarıçapı $e^a$ olan çembere gider.

::: figure fig:cps-exp-grid {fig=n5-cps-exp-grid width=0.75}
(a) Düzlemin bir ızgarası: $k = -3, \dots, 4$ için $y = k\pi/4$ doğruları ve $x = -1, -1/2, 0, 1/2, 1$ doğruları. (b) Bunların $e^z$ altındaki görüntüleri. Yatay doğrular $k\pi/4$ açılarındaki ışınlara, düşey doğrular ise $e^{-1} = 0.368$, $0.607$, $1$, $1.649$ ve $e = 2.718$ yarıçaplı çemberlere gider. Doğrular ve görüntüleri dik açıyla kesişir.
:::

## $2\pi i$ periyodu

::: theorem thm:cps-exp-periodic (Üstel fonksiyonun periyotları)
Her $z$ için $e^{z + 2\pi i} = e^z$ olur. Ayrıca ancak ve ancak bir $k$ tam sayısı için $z = 2\pi i k$ ise $e^z = 1$ olur. Böylece ancak ve ancak $z - w \in 2\pi i \mathbb{Z}$ ise $e^z = e^w$ olur.
:::

::: proof
@eq:cps-euler gereğince $e^{2\pi i} = \cos 2\pi + i \sin 2\pi = 1$ olur ve toplama kuralı $e^{z + 2\pi i} = e^z$ verir. $e^{x + iy} = 1$ olsun. O zaman $e^x = 1$, yani $x = 0$ olur ve $\cos y = 1$, $\sin y = 0$ olur. Sinüsün sıfırları $k\pi$ sayılarıdır (@prop:elem-periodic) ve $\cos k\pi = (-1)^k$ olduğundan $y = k\pi$ ve $k$ çifttir. Son iddia, $e^z = e^w$ ifadesinin $e^{z - w} = 1$ demek olmasından çıkar.
:::

::: lean thm:cps-exp-periodic
:::

::: proposition prop:cps-exp-strip (Temel şerit)
$S = \{ z : -\pi < \operatorname{Im} z \le \pi \}$ olsun. Üstel fonksiyon $S$'yi birebir olarak $\mathbb{C} \setminus \{0\}$ üzerine dönüştürür. Açık $-\pi < \operatorname{Im} z < \pi$ şeridini, $(-\infty, 0]$ ışını çıkarılmış düzlem üzerine dönüştürür.
:::

::: proof
@thm:cps-exp-add gereğince $0$ değeri hiçbir zaman alınmaz. $w \ne 0$ olsun ve $\theta \in (-\pi, \pi]$, $w$'nin [[principal-value-argument|esas argümanı]] olsun (@def:hol-argument). O zaman $z = \ln |w| + i\theta$ sayısı $S$'dedir ve $e^z = |w| e^{i\theta} = w$ olur. $z, z' \in S$ için $e^z = e^{z'}$ ise @thm:cps-exp-periodic gereğince $z - z' = 2\pi i k$ olur. $z$ ve $z'$'nün sanal kısımları $2\pi$'den az farklıdır, bu yüzden $k = 0$ olur. $\operatorname{Im} z = \pi$ doğrusunun görüntüsü açık $(-\infty, 0)$ ışınıdır, bu da ikinci iddiayı verir.
:::

::: lean prop:cps-exp-strip
:::

@fig:cps-exp-strip şeridi ve görüntüsünü gösteriyor. Şeritteki bir $a < \operatorname{Re} z < b$ dikdörtgeni, $e^a < |w| < e^b$ halkasına gider.

::: figure fig:cps-exp-strip {fig=n5-cps-exp-strip width=0.75}
(a) $-\pi < \operatorname{Im} z \le \pi$ şeridi ve içindeki $-1 < \operatorname{Re} z < 1$ dikdörtgeni. (b) Üstel fonksiyon şeridi birebir olarak $0$ çıkarılmış düzlem üzerine, dikdörtgeni de $0.368 < |w| < 2.718$ halkası üzerine dönüştürür. Gerçek eksen pozitif gerçek eksene, üst kenar $\operatorname{Im} z = \pi$ ise negatif gerçek eksene gider.
:::

## Üstelin hesaplanması

@eq:cps-exp-series serisi her $z$ için yakınsar ama $|z|$ büyükken $e^z$'yi hesaplamak için kötü bir yoldur. $z = 100i$ için en büyük terimlerin modülü yaklaşık $10^{42}$'dir, toplamın modülü ise $1$'dir. Toplama kuralı daha iyi bir yol verir: $e^z = (e^{z/2^k})^{2^k}$.

::: algorithm alg:cps-exp (Yarılama ve kare alma ile üstel)
1. girdi: $z$
2. $u = z$ ve $k = 0$ olsun; $|u| > 1/2$ iken $u = u/2$ ve $k = k + 1$ yapın
3. $e^u$ serisini, kuyruk için $2|u|^{n+1}/(n + 1)!$ sınırı birim yuvarlama hatasından küçük olana kadar toplayın
4. $w$ bu toplam olsun; $w$'nin karesini $k$ kez alın
5. $w$'yi ve bağıl hatası için $(1 + \delta)^{2^k} - 1$ sınırını döndürün; burada $\delta$, toplamın bağıl hatasının sınırıdır
:::

$|u| \le 1/2$ için kuyruk, en çok $17$ terimden sonra $2^{-53}$ birim yuvarlama hatasının altına iner. Her kare alma bağıl hatayı iki katına çıkarır, bu yüzden hata yaklaşık $2^k < 4|z|$ katına çıkar. @exr:cps-exp-compute, hiçbir yöntemin bundan çok daha iyi olamadığını gösterir.

$z = 100i$ için program $8$ kez yarılar ve $14$ terim toplar; bağıl hata $1.1 \times 10^{-14}$ olur. Düz seri aynı sayı için $1.2 \times 10^{26}$ verir.

::: check chk:cps-exponential
1. $e^{2 + i\pi/3}$ sayısını $a + bi$ biçiminde yazın.
2. $e^z = -2$ olan bütün $z$ sayılarını bulun.
3. $|e^{iz}| = e^{-\operatorname{Im} z}$ olduğunu gösterin ve $e^{iz}$'nin üst yarı düzlemde sınırlı olduğunu çıkarın.
:::
