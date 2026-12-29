---
title: Spektrum
source: content/N24-integral-equations/11-index-theorems/05-gkrn-spectrum.md
source_hash: "189373a5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İndeks teoremi, $T(a) - \lambda$'nın bir Fredholm operatörü olduğu bütün $\lambda$'ları bulur. Spektrumu bulmak için $T(a) - \lambda$'nın ne zaman tersinir olduğunu da bilmeliyiz. İndeksi 0 olan genel bir operatörün sıfır uzayında 0'dan farklı bir vektör bulunabilir. Lewis Coburn'ün bir lemması bunu Toeplitz operatörleri için dışlar.

## İki sıfır uzayından biri sıfırdır

::: lemma lem:gkrn-coburn (Coburn lemması) {lean="none: rests on thm:tplz-log-integrable"}
$a \in L^\infty(\mathbb{T})$ ve $a \ne 0$ olsun. O zaman $\ker T(a) = \{0\}$ ya da $\ker T(a)^* = \{0\}$'dır.
:::

::: proof
$f \in \ker T(a)$ ve $g \in \ker T(a)^* = \ker T(\overline{a})$ olsun ve $f \ne 0$, $g \ne 0$ olduğunu varsayın. $a = 0$ olduğunu gösteriyoruz. $\varphi = a f \overline{g}$ fonksiyonu $L^1(\mathbb{T})$'dedir.

$P(af) = 0$'dan, $af$'nin yalnızca negatif indisli katsayıları olduğunu biliriz. Demek ki $u \in H^2$ ile $\overline{af} = z u$'dur ve $\overline{\varphi} = (zu) \, g$, $H^2$'deki iki fonksiyonun çarpımıdır. @lem:tplz-products gereğince 0 indisli katsayısı $(zu)(0) \, g(0) = 0$'dır ve negatif indisli katsayıları 0'dır. Demek ki $\varphi$ için, bütün $n \ge 0$'larda $\varphi_n = 0$'dır.

$P(\overline{a} g) = 0$'dan aynı biçimde $v \in H^2$ ile $\overline{\overline{a} g} = a \overline{g} = z v$ elde ederiz. Demek ki $\varphi = f \cdot zv$'dir ve bütün $n \le 0$'lar için $\varphi_n = 0$'dır.

Demek ki $\varphi$'nin bütün Fourier katsayıları 0'dır ve hemen hemen her yerde $\varphi = 0$'dır (@thm:fser-uniqueness). @thm:tplz-log-integrable gereğince $f$ ve $g$ hemen hemen her yerde 0'dan farklıdır. Demek ki hemen hemen her yerde $a = 0$'dır.
:::

Bu sonuç **Coburn lemması**dır (Coburn's lemma). Sembolün sürekli olması gerekmez. İspat, iki sıfır uzayı vektörünü $a f \overline g$'nin katsayılarının iki yarısı için kullanır. $f$ yüzünden bir yarı 0'dır, $g$ yüzünden de öteki yarı 0'dır.

Demek ki Fredholm operatörü olan bir Toeplitz operatöründe iki engelden yalnızca biri bulunabilir. Operatör ya birebirdir ya da görüntüsü bütün uzaydır. O zaman indeksi iki boyutu da verir:
$$ \dim \ker T(a) = \max(\operatorname{ind} T(a), 0) , \qquad \operatorname{codim} \operatorname{ran} T(a) = \max(-\operatorname{ind} T(a), 0) . $$ {#eq:gkrn-both-dimensions}

## Sürekli bir sembolün spektrumu

::: theorem thm:gkrn-spectrum (Bir Toeplitz operatörünün spektrumu) {lean="none: rests on thm:gkrn-gohberg-krein"}
$a \in C(\mathbb{T})$ olsun.

1. $T(a)$, ancak ve ancak $a$'nın $\mathbb{T}$ üzerinde sıfırı yoksa ve $\operatorname{wind} a = 0$ ise tersinirdir.
2. $T(a)$'nın spektrumu şudur:
$$ \sigma(T(a)) = a(\mathbb{T}) \, \cup \, \{ \lambda \in \mathbb{C} \setminus a(\mathbb{T}) : \operatorname{wind}(a - \lambda) \ne 0 \} . $$ {#eq:gkrn-spectrum}
3. $\lambda \notin a(\mathbb{T})$ ve $\kappa = \operatorname{wind}(a - \lambda)$ olsun. $\kappa < 0$ ise $\lambda$, $T(a)$'nın $|\kappa|$ bağımsız özvektörlü bir özdeğeridir ve $T(a) - \lambda$ örtendir. $\kappa > 0$ ise $T(a) - \lambda$ birebirdir ve görüntüsü, koboyutu $\kappa$ olan kapalı bir uzaydır.
:::

::: proof
1. $T(a)$ tersinirse indeksi 0 olan bir Fredholm operatörüdür. @thm:gkrn-gohberg-krein gereğince $a$'nın sıfırı yoktur ve $\operatorname{wind} a = 0$'dır. Tersine, $a$'nın bu özellikleri olsun. O zaman $T(a)$, indeksi 0 olan bir Fredholm operatörüdür ve @eq:gkrn-both-dimensions gereğince birebir ve örtendir. Birebir örten sınırlı bir operatörün sınırlı bir tersi vardır (@thm:omap-bounded-inverse).

2. Bu, $a - \lambda$ sembolü için 1. maddedir, çünkü $T(a) - \lambda = T(a - \lambda)$'dır.

3. $T(a - \lambda)$'nın indeksi $-\kappa$'dır. @eq:gkrn-both-dimensions eşitliklerini, görüntü için de @lem:fred-closed-range lemmasını kullanın.
:::

Spektrum, sayısı 0 olan delikler dışında, delikleri doldurulmuş eğridir. Bu, @thm:tplz-hartman-wintner teoremini sürekli semboller için keskinleştirir: spektrum eğriyi içerir ve eğrinin dışbükey örtüsünün içindedir; şimdi aradaki hangi noktaların ona ait olduğunu da biliyoruz. Gerçek değerli bir sembol için eğri, ileri geri gidilen bir aralıktır. Hiçbir noktanın dolanım sayısı 0'dan farklı değildir ve sürekli semboller için yeniden @cor:tplz-real-symbol sonucunu elde ederiz. $H^\infty$'daki bir sembol için sayılar hiçbir zaman negatif değildir ve doldurulmuş deliklerin noktaları, $|z| < 1$ olan ve eğri üzerinde bulunmayan $a(z)$ değerleridir.

::: example ex:gkrn-ellipse (Bir elips ve içi)
$a(z) = z + \frac{1}{4z}$ olsun. $z = e^{i\theta}$'da
$$ a(e^{i\theta}) = \tfrac54 \cos\theta + \tfrac34 \, i \sin\theta . $$ {#eq:gkrn-ellipse}
Eğri, yarı eksenleri $\frac54$ ve $\frac34$, odakları $\pm 1$ olan bir elipstir. Her iç noktanın çevresini pozitif yönde bir kez dolanır. Demek ki $\sigma(T(a))$, içiyle birlikte elipstir. İçerideki $\lambda$ için $T(a) - \lambda$ birebirdir ve bir koşulu vardır. Eşlenik operatörün sembolü $\frac1z + \frac z4$'tür ve $\overline{\lambda}$ onun bir özdeğeridir.

$T_n(a)$ sonlu matrislerinin köşegeninin altında 1, üstünde $\frac14$ vardır. $\Delta = \operatorname{diag}(1, 2, 4, \dots, 2^{n-1})$ ile $\Delta^{-1} \, T_n(a) \, \Delta$ matrisinin iki yerde de elemanı $\frac12$'dir. Demek ki $T_n(a)$'nın özdeğerleri, köşegenin yanlarında $\frac12$ bulunan simetrik matrisinkilerdir. Bunlar
$$ \lambda_j = \cos \frac{j\pi}{n+1} , \qquad j = 1, \dots, n , $$ {#eq:gkrn-ellipse-eigenvalues}
ve simetrik matrisin özvektörleri $\big( \sin \frac{jl\pi}{n+1} \big)_{l = 1}^n$'dir. Bütün sonlu matrislerin bütün özdeğerleri, odakların arasındaki, $-1$'den $1$'e giden doğru parçası üzerindedir. $T(a)$'nın spektrumu ise alanı olan bir bölgedir (@fig:gkrn-spectrum, solda).
:::

::: figure fig:gkrn-spectrum {fig=n24-gkrn-spectrum width=0.95}
$T(a)$'nın spektrumu, boyalı bölgelerle birlikte eğridir. Noktalar $T_{40}(a)$'nın 40 özdeğeridir. Solda: $a(z) = z + \frac{1}{4z}$. Sağda: $a(z) = z^2 + \frac{1}{2z}$. Sayılar $a - \lambda$'nın dolanım sayılarıdır.
:::

## Öteki noktalar nerede?

$T_n(a)$ matrisleri $T(a)$'nın köşeleridir ve her $f$ için $T_n(a) P_n f \to T(a) f$'dir; burada $P_n$, $f$'nin ilk $n$ katsayısını tutar ve ötekilerin yerine 0 koyar. Buna karşın özdeğerleri spektrumun çoğu noktasına yaklaşmaz. @ex:gkrn-ellipse örneğinde $\lambda = \frac i2$ sayısı $T(a)$'nın spektrumundadır ve $T_n(a) - \lambda$ matrislerinin hepsi tersinirdir. $n$ büyürken bir şey ters gitmek zorundadır ve bu, ters matrislerin büyüklüğüdür.

| $\lVert (T_n(a) - \lambda)^{-1} \rVert$ | $n = 10$ | $n = 20$ | $n = 40$ |
| --- | --- | --- | --- |
| $\lambda = \frac i2$, elipsin içinde | 21.37 | 183.8 | 12749 |
| $\lambda = i$, dışarıda | 2.703 | 3.366 | 3.764 |
| $\lambda = \frac32 i$, dışarıda | 1.206 | 1.289 | 1.320 |

Tablo `examples/N24/index` paketinin `InverseNorm` fonksiyonuyla yapıldı. Elipsin içinde norm, $n = 20$'den $n = 40$'a 69.4 katına çıkar. Nedeni bir sıfır uzayı vektörüdür. $a - \frac i2$'nin sıfırları, mutlak değerleri 0.809 ve 0.309 olan $\frac{1 \pm \sqrt5}{4} i$'dir. Eşlenik operatörün, $H^2$'de, katsayıları $0.809^j$ gibi azalan bir sıfır uzayı vektörü vardır. Onun ilk $n$ katsayısı, $\lVert (T_n(a) - \lambda)^* x \rVert$'i $0.809^n$ mertebesinde olan bir $x$ vektörü oluşturur. Demek ki ters matrisin normu en az $1.236^n$ gibi büyür ve $1.236^{20} = 69.3$'tür.

::: pitfall pit:gkrn-finite-spectrum (Köşelerin özdeğerleri)
Bir operatörün spektrumunu hesaplamak için, matrisinin büyük köşelerinin özdeğerlerini hesaplamak yetmez. Öz-eşlenik Toeplitz operatörleri için bu işler (@sec:tplz-eigenvalues), ama $z + \frac{1}{4z}$ sembolü için bir bölge yerine bir doğru parçası bulur. $\lVert (T_n(a) - \lambda)^{-1} \rVert$'i büyük olan $\lambda$ sayıları bölgeyi gösterir. Bunlar matrisin *sözde spektrum*unu oluşturur.
:::

İndeksi 0 olan semboller için durum iyidir. $a$ sürekliyse ve $T(a)$ tersinirse büyük $n$ için $T_n(a)$ matrisleri tersinirdir ve terslerin normları sınırlı kalır (@exr:gkrn-finite-section). Bu, Toeplitz operatörleri için, @sec:whop-finite-section kısmındaki sonlu kesit yöntemidir.

::: check chk:gkrn-spectrum
1. $T(z + z^{-1})$'in ve $T(2z)$'nin spektrumunu bulun.
2. Bir sembolün eğrisi bir sekizdir. İlmeklerden biri pozitif yönde, öteki negatif yönde dolanılır. $T(a)$'nın spektrumu nedir ve özdeğerleri nerededir?
3. $a \in C(\mathbb{T})$ olsun ve $T(a)$'nın sıfır uzayında iki bağımsız vektör bulunsun. $a$'nın $\mathbb{T}$ üzerinde sıfırı yoksa $T(a)$'nın görüntüsü hakkında ne söyleyebilirsiniz?
:::
