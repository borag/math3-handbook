---
title: Kenarın yakınında
source: content/N24-integral-equations/12-numerical-methods/07-nyst-close.md
source_hash: "b8a17367"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir sınır integral denkleminin çözümü, eğri üzerinde bir yoğunluktur ve onun düğümlerdeki değerlerinin 14 doğru basamağı olabilir. Ama bu yoğunluğun bir $x$ noktasındaki potansiyeli bir integral daha gerektirir ve onun çekirdeğinin, $x$'in eğriye uzaklığında bir kutbu vardır. @sec:layr-opening kısmında 64 düğümle toplamın $(1.9, 0)$ noktasındaki hatası $.0085$ idi; oysa yoğunluk, yuvarlama dışında, kesindi. Aynı şey @ex:plem-distances örneğinde bir Cauchy integrali için olur. Önce toplamın kapalı bir biçiminin olduğu bir örneğe bakıyor, sonra onu üç yolla onarıyoruz.

## Kapalı biçimi olan bir örnek

::: proposition prop:nyst-close-example (1 sabitinin Cauchy integrali) {lean="none: the library has no trapezoid rule for periodic functions"}
$\gamma(t) = e^{it}$ olsun, $0 \le j < N$ için $\zeta_j = e^{2\pi ij/N}$ olsun ve $S_N(z)$, $\frac{1}{2\pi i} \int_{|\zeta| = 1} \frac{d\zeta}{\zeta - z}$ integrali için $N$ eşit adımlı kural olsun. $z^N \ne 1$ olan bütün $z$'ler için
$$ S_N(z) = \frac1N \sum_{j=0}^{N-1} \frac{\zeta_j}{\zeta_j - z} = \frac{1}{1 - z^N} . $$ {#eq:nyst-close-sum}
İntegral $|z| < 1$ için 1, $|z| > 1$ için 0'dır. Demek ki hata içeride $\frac{z^N}{1 - z^N}$, dışarıda $\frac{1}{1 - z^N}$'dir. $0 < d < 1$ olsun. $|z| = 1 - d$ ya da $|z| = \frac{1}{1 - d}$ olan her noktada hata en çok
$$ \frac{e^{-dN}}{1 - e^{-dN}} . $$
kadardır. $N \ge \frac1d \log \big( 1 + \frac1\varepsilon \big)$ için $\varepsilon$'dan küçüktür. $z = 1 - d$ noktasında en az $(1 - d)^N$'dir.
:::

::: proof
$\zeta = e^{it}$ ile $\frac{1}{2\pi i} d\zeta = \frac{1}{2\pi} \zeta \, dt$'dir, dolayısıyla her düğümün ağırlığı $\frac{\zeta_j}{N}$'dir. $|z| < 1$ olsun. Geometrik seri şunu verir:
$$ \frac1N \sum_j \frac{1}{1 - z \zeta_j^{-1}} = \sum_{m=0}^\infty z^m \cdot \frac1N \sum_j \zeta_j^{-m} . $$
İçteki ortalama, $N$ sayısı $m$'yi bölüyorsa 1, aksi hâlde 0'dır. Demek ki toplam $\sum_{l \ge 0} z^{lN} = \frac{1}{1 - z^N}$'dir. @eq:nyst-close-sum eşitliğinin iki tarafı da $z$'nin rasyonel fonksiyonudur, dolayısıyla tanımlı oldukları her yerde eşittirler. Hata için $q = (1 - d)^N$ koyun. O zaman $q \le e^{-dN}$'dir. $|z| = 1 - d$ için hata en çok $\frac{q}{1 - q}$'dur. $|z| = \frac{1}{1 - d}$ için en çok $\frac{1}{q^{-1} - 1}$'dir ve bu aynı sayıdır. $\frac{q}{1 - q}$ fonksiyonu $q$ ile büyür. $q \le e^{-dN}$ ile, $e^{dN} \ge 1 + \frac1\varepsilon$ ise $\frac{1}{e^{dN} - 1}$ sınırı en çok $\varepsilon$'dur. $z = 1 - d$ için hata $\frac{q}{1 - q} \ge q$'dur.
:::

İntegrali alınan fonksiyon olabildiğince basittir ve sınır yine de yalnızca $dN$ çarpımına bağlıdır. Düğümler arasındaki uzaklık $h = \frac{2\pi}{N}$'dir ve $e^{-dN} = e^{-2\pi d/h}$'dir. Demek ki hata $\frac dh$'nin bir fonksiyonudur. $h$ uzaklığında yaklaşık $1.9 \cdot 10^{-3}$, $5h$ uzaklığında yaklaşık $2.3 \cdot 10^{-14}$'tür. Genel bir eğri için @thm:nyst-periodic aynı resmi verir. $\gamma(\tau) - z$ fonksiyonu, $\gamma(t_0)$, $\Gamma$'nın $z$'ye en yakın noktası olmak üzere, $\tau = t_0 + \frac{id}{|\gamma'(t_0)|}$'ın ya da eşleniğinin yakınında 0'dır. $\gamma(t_0)$ yakınındaki düğümler arasındaki uzaklık $h \approx \frac{2\pi}{N} |\gamma'(t_0)|$'dır ve hata yine yaklaşık $e^{-2\pi d/h}$'dir. A. H. Barnett buna 5h kuralı der [@barnett2014]: $5h$ ya da daha büyük uzaklıkta düz toplam yaklaşık 14 basamak doğrudur. @fig:nyst-near hatayı bir elips için gösterir.

::: figure fig:nyst-near {fig=n24-nyst-near width=0.8}
@sec:layr-opening kısmındaki elipsin içindeki potansiyel için düz toplamın 32 düğümle hatası. En koyu hücrelerin hatası $10^{-1}$'den büyüktür ve her daha açık basamak bir 100 çarpanı demektir. Kesikli eğriler, @eq:nyst-inner-width genişliği $a'$'nün $.4$, $.25$ ve $.1$ olduğu, aynı odaklı elipslerdir. Çarpı işareti $(1.9, 0)$ noktasıdır.
:::

## Üç onarım

$\varphi$ gerçek yoğunluk ve $u$, onun $\Gamma$'nın içindeki $z = x_1 + ix_2$ noktalarındaki @eq:layr-opening-u çift tabaka potansiyeli olsun. Karmaşık $n$ sayısı dış normal olsun. O zaman $\zeta = y_1 + iy_2$ ile $\frac{(x - y) \cdot n}{|x - y|^2} = \operatorname{Re} \frac{n}{z - \zeta}$'dır ve $n \, ds = -i \, d\zeta$'dır. Demek ki
$$ u(x) = -\operatorname{Re} \Phi(z) , \qquad \Phi(z) = \frac{1}{2\pi i} \int_\Gamma \frac{\varphi(\zeta)}{\zeta - z} \, d\zeta \approx \sum_j \frac{\varphi_j \, n_j w_j}{2\pi (\zeta_j - z)} . $$ {#eq:nyst-double-cauchy}
Potansiyel için her onarım Cauchy integrali için de bir onarımdır ve bunun tersi de doğrudur.

*Bir sabit çıkarın.* $\zeta_0$, $z$'nin yakınında bir düğüm olsun. @lem:layr-gauss gereğince 1 yoğunluğunun içerideki potansiyeli $-1$'dir. Demek ki
$$ u(x) = -\varphi(\zeta_0) + \int_\Gamma \frac{(x - y) \cdot n(y)}{2\pi |x - y|^2} \, \big( \varphi(y) - \varphi(\zeta_0) \big) \, ds(y) . $$ {#eq:nyst-subtract}
Bu, @alg:plem-near algoritmasıdır. Yeni yoğunluk, çekirdeğin büyük olduğu yerde küçüktür, dolayısıyla hata küçük bir çarpanla çarpılır. Ama çekirdeğin kutupları oldukları yerdedir ve üs değişmez. @ex:plem-distances örneğindeki hatanın, düğümler arasındaki uzaklık $d$'den büyük olduğu sürece, $n$ ile azalmamasının nedeni budur. $e^{-2\pi d/h}$ çarpanı ancak $h$ yaklaşık $d$ kadar küçük olduğunda etkisini gösterir. $d = 0$'da integrali alınan fonksiyon pürüzsüz olur ve başka bir şey gerekmez. Eğri üzerindeki noktalar için @alg:plem-singular kuralı, noktadan tek sayıda adım uzaklıktaki düğümleri alır. Büyük terimler simetri gereğince birbirini götürür ve kalan, pürüzsüz bir fonksiyon için $\frac n2$ eşit adımlı kuraldır. Demek ki onun hızını @thm:nyst-periodic verir.

*Daha çok düğüm alın.* Yoğunluğun genişliği, çekirdeğin eğri üzerindeki $a$ genişliğidir ve bu, potansiyelinkinden çok daha büyük olabilir. Demek ki $\varphi$'nin $N$ değeri onu belirler ve trigonometrik interpolasyon onun $mN$ parametredeki değerlerini verir. Sonra $mN$ adımlı kuralı kullanırız. Sistem küçük kalır ve yalnızca son toplamın daha çok terimi vardır. Bu onarım üssü $a'N$'den $ma'N$'ye değiştirir ve sabit bir $m$ ile, $d \ge \frac{5h}{m}$ olan bütün noktalar için işe yarar. $d \to 0$ iken $m$ tam sayısının büyümesi gerekir.

*Başka bir nokta çevresinde açın.* $\Phi$ fonksiyonu $\Gamma$'nın içinde holomorftur, dolayısıyla her $c$ iç noktasının çevresindeki bir diskte Taylor serisinin toplamıdır. $\Gamma$'ya uzaklığı kural için güvenli olan bir $c$ merkezi alır, orada birkaç katsayı hesaplar ve seriyi $z$'de kullanırız. Katsayılar $\Gamma$ üzerinde $(\zeta - c)^{-l-1}$ çekirdekli integrallerdir ve @eq:nyst-double-cauchy şunu verir:
$$ a_l = \frac{1}{2\pi i} \int_\Gamma \frac{\varphi(\zeta)}{(\zeta - c)^{l+1}} \, d\zeta \approx \sum_j \frac{\varphi_j \, n_j w_j}{2\pi (\zeta_j - c)^{l+1}} . $$ {#eq:nyst-local-coefficients}
$\sum_{l \le p} a_l (z - c)^l$ polinomu $\Phi$'nin bir **yerel açılım**ıdır (local expansion), yöntem de **açılımla kuadratür**dür (quadrature by expansion). Onu A. Klöckner, A. Barnett, L. Greengard ve M. O'Neil geliştirdi [@klockner2013].

```go file=examples/N24/nystrom/near.go region=local
a := make([]complex128, p+1)
for j := range phi {
    y := complex(q.X[j], q.Y[j])
    n := complex(q.NX[j], q.NY[j])
    term := n * complex(phi[j]*q.W[j]/(2*math.Pi), 0)
    for l := range a {
        term /= y - c
        a[l] += term
    }
}
return a
```

## Bir yerel açılımın iki hatası

::: proposition prop:nyst-local-expansion (Kesme ve kuadratür) {lean="none: the library has no trapezoid rule for periodic functions"}
$\gamma$, parametresinin periyodu $2\pi$ olan kapalı bir eğri, $\Phi$, $\varphi$'nin $\Gamma$'nın içindeki Cauchy integrali ve $c$ içeride bir nokta olsun. $a_l$, @eq:nyst-local-coefficients sayıları ve $a_l^N$, $N$ eşit adımlı kuralın onlar için verdiği değerler olsun.

1. $\Phi$'nin $|z - c| < R$ diskinde $|\Phi| \le M$ olan holomorf bir fonksiyona genişlediğini varsayın. $0 < \theta < 1$ olsun. O zaman $|z - c| \le \theta R$ ve her $p \ge 0$ için
$$ \Big| \Phi(z) - \sum_{l=0}^p a_l (z - c)^l \Big| \le \frac{M \, \theta^{p+1}}{1 - \theta} . $$
2. $r > 0$ ve $a > 0$ olsun. $\gamma$ ve $\varphi \circ \gamma$'nın $|\operatorname{Im} \tau| < a$ şeridinde holomorf fonksiyonlara genişlediğini ve orada $|\varphi(\gamma(\tau)) \gamma'(\tau)| \le M'$ ve $|\gamma(\tau) - c| \ge \frac r2$ olduğunu varsayın. O zaman $|z - c| \le r$ ve her $p \ge 0$ için
$$ \Big| \sum_{l=0}^p (a_l^N - a_l) (z - c)^l \Big| \le \frac{2^{p+3} \, M'}{r \, (e^{aN} - 1)} . $$
:::

::: proof
1. Cauchy integralinin $l$ kez türevini alıp $l!$'e böldüğümüzde gördüğümüz gibi, $a_l$ katsayıları $\Phi$'nin $c$'deki Taylor katsayılarıdır. Yarıçapları $R$'ye kadar olan çemberler üzerinde Cauchy kestirimi gereğince $|a_l| \le M R^{-l}$'dir. Kalan en çok $\sum_{l > p} M \theta^l$'dir.
2. $a_l$ için integrali alınan fonksiyon $\frac{1}{2\pi i} \varphi(\gamma(\tau)) \gamma'(\tau) (\gamma(\tau) - c)^{-l-1}$'dir. Şeritte holomorftur ve en çok $\frac{M'}{2\pi} \big( \frac2r \big)^{l+1}$'dir. Demek ki @eq:nyst-periodic-bound $|a_l^N - a_l| \le \frac{2M'}{e^{aN} - 1} \big( \frac2r \big)^{l+1}$ verir. $|z - c| \le r$ için toplam en çok şudur:
$$ \frac{2M'}{e^{aN} - 1} \cdot \frac1r \sum_{l=0}^p 2^{l+1} \le \frac{2M'}{r (e^{aN} - 1)} \cdot 2^{p+2} . $$
:::

$r$, $c$'nin $\Gamma$'ya uzaklığı olsun ve şeritte $|\gamma'| \le G$ olsun. O zaman $|\gamma(\tau) - \gamma(\operatorname{Re} \tau)| \le G |\operatorname{Im} \tau|$'dur, dolayısıyla şerit o kadar genişse madde 2, $a = \frac{r}{2G}$ ile geçerlidir. Güvenli bir uzaklığın nedeni budur: $aN$, $\frac rh$ ile orantılıdır ve $D$ basamak için $aN$ yaklaşık $p \log 2 + D \log 10$'dan büyük olmalıdır. Birinci hata $p$ ile ve daha küçük bir $\theta$ ile küçülür, ikincisi $p$ ile büyür. Demek ki sabit bir $N$ için en iyi bir $p$ vardır ve daha çok terim sonucu kötüleştirir.

Madde 1 eğriye kadar ve onun ötesinde geçerlidir. $\varphi$ ve $\gamma$'nın holomorf genişlemeleri varsa $\Phi$, eğrinin içinden, onu kapsayan daha büyük bir bölgeye genişler ve $R$, $c$'nin $\Gamma$'ya uzaklığından büyük olabilir. Demek ki seri, $\Phi$'nin, $\Gamma$'nın $c$'ye en yakın noktasındaki limitini de verir.

Panellerinin uzunluğu $h$ olan bir bileşik kuralda merkez eğriyle birlikte gider: $\Gamma$'nın her noktasında, $h$ ile orantılı bir $r$ uzaklığında bir merkez alınır. Helmholtz denkleminin tek tabaka potansiyeli ve her panelde $q$ düğümlü Gauss kuralı için [@klockner2013] makalesinin 1. teoremi hatayı $C r^{p+1} + C' \big( \frac{h}{4r} \big)^{2q}$ ile sınırlar. Burada $C$ ve $C'$ yoğunluğa, $p$'ye ve $q$'ya bağlıdır. Demek ki iyi bir sonuç için $r > \frac h4$ gerekir. $r = \frac h2$ ile ikinci terim $h \to 0$ iken 0'a yakınsamaz. Yalnızca küçüktür ve $q$, terim istenen doğruluğun altında kalacak biçimde seçilir. Analitik eğriler ve eşit adımlar için [@barnett2014] makalesinin 11. teoremi, çift tabakanın üstel olarak azalan bir hatası olduğunu gösterir. Bu teoremleri burada ispatlamıyoruz.

::: example ex:nyst-close ($(1.9, 0)$ noktası)
Yine @sec:layr-opening kısmının elipsini ve verisini alıyoruz. $z = 1.9$'da @eq:nyst-inner-width genişliği $.112$'dir. $c = 1.6$ merkezinde $w$ sayıları gerçek değildir, $|w|^2 = \frac13$'tür ve genişlik $\frac12 \log 3 = .549$'dur. Tabloda, $u = 6.6859$ olan $(1.9, 0)$'daki $|u_N - u|$ hataları vardır.

| $N$ | 16 | 32 | 64 | 128 | 256 |
| --- | --- | --- | --- | --- | --- |
| düz toplam | $2.2$ | $.32$ | $8.5 \cdot 10^{-3}$ | $6.4 \cdot 10^{-6}$ | $3.6 \cdot 10^{-12}$ |
| sabit çıkarılmış | $5.2 \cdot 10^{-2}$ | $7.4 \cdot 10^{-3}$ | $2.0 \cdot 10^{-4}$ | $1.5 \cdot 10^{-7}$ | $7.7 \cdot 10^{-14}$ |
| $4N$ düğümlü toplam | $8.5 \cdot 10^{-3}$ | $6.4 \cdot 10^{-6}$ | $3.6 \cdot 10^{-12}$ | $< 10^{-14}$ | $< 10^{-14}$ |
| açılım, $p = 5$ | $.81$ | $1.8 \cdot 10^{-3}$ | $5.2 \cdot 10^{-6}$ | $5.2 \cdot 10^{-6}$ | $5.2 \cdot 10^{-6}$ |
| açılım, $p = 10$ | $1.9$ | $5.5 \cdot 10^{-2}$ | $3.5 \cdot 10^{-10}$ | $2.3 \cdot 10^{-13}$ | $2.3 \cdot 10^{-13}$ |
| açılım, $p = 15$ | $2.2$ | $.30$ | $8.4 \cdot 10^{-5}$ | $< 10^{-14}$ | $< 10^{-14}$ |

Çıkarma, bütün büyük $N$'ler için hatayı 43'e böler ve hız aynı kalır. Üçüncü satır, $N$ yerine $4N$ konmuş birinci satırdır, dolayısıyla interpolasyon doğruluktan bir şey götürmez. Son üç satırda iki hata da görülür. $p = 5$ için $5.2 \cdot 10^{-6}$ kesme hatası bütün $N$'ler için kalır. $N = 32$ ve $N = 64$ için $p = 10$'dan $p = 15$'e geçmek sonucu kötüleştirir. Merkezin eğriye uzaklığı $.4$'tür. $N = 128$ için bu, $h$, $(2, 0)$ yakınındaki düğümler arasındaki uzaklık olmak üzere, $8h$'dir ve 16 terim tam doğruluğu verir.

$p = 10$ ile aynı serinin, eğrinin $(2, 0)$ noktasındaki hataları $N = 64$ için $2.5 \cdot 10^{-6}$ ve $N = 128$ için $5.4 \cdot 10^{-12}$'dir. Burada $u = f$, eğri üzerinde verilen değerdir.
:::

Uygulamada onarımlar birlikte kullanılır. İnterpolasyonla bulunan $4N$ değerle, Barnett'in $p = 10$ olan bir örnek için bildirdiği gibi, $a_l$ katsayıları yaklaşık $2.5h$ uzaklıktaki bir merkez için doğrudur. $x$ noktalarının çoğu eğriden uzaktadır ve orada $N$ terimli düz toplam doğrudur. Birçok merkez için katsayılar ve birçok noktadaki toplamlar aynı türden bir iştir ve bunun hızlı bir çözümü vardır. Sonraki kısmın konusu budur.

::: check chk:nyst-close
1. @prop:nyst-close-example önermesindeki kural, $|z| = .99$'da $10^{-10}$ hata için kaç düğüm gerektirir? $|z| = .999$'da cevap nedir?
2. $N = 100$ olsun. @eq:nyst-close-sum içindeki $S_N(z)$'nin, bir düğüme yakın olan $z = .999$'daki değeri nedir ve iki düğümün arasındaki $z = .999 \, e^{i\pi/100}$'deki değeri nedir?
3. $c$ çevresindeki bir açılım, $|z - c| = \frac R2$ olan $z$'de kullanılıyor. Kaç terim kesme hatasını $10^{-6} M$'den küçük yapar?
:::
