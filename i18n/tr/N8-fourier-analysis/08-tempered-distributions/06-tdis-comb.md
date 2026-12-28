---
title: "Periyodik distribüsyonlar ve Dirac tarağı"
source: content/N8-fourier-analysis/08-tempered-distributions/06-tdis-comb.md
source_hash: "121743fd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Her tam sayıya bir birim kütle koyun. Sonuç, $\mathbb{R}$ üzerinde toplam kütlesi sonsuz olan bir ölçüdür ve dönüşümü aynı ölçüdür. Bu, Bölüm 7'nin Poisson toplama formülünün $\mathcal{S}'(\mathbb{R})$ üzerinde tek bir ifade olarak okunmasıdır.

## Tarak

::: definition def:tdis-comb (Dirac tarağı)
$L$, $\mathbb{R}^n$'de bir kafes olsun. $L$'nin **Dirac tarağı** (Dirac comb) şu ılımlı distribüsyondur:
$$ \delta_L = \sum_{v \in L} \delta_v , \qquad \delta_L(\varphi) = \sum_{v \in L} \varphi(v) . $$ {#eq:tdis-comb}
$L = \mathbb{Z}$ için bu, tam sayıların tarağıdır.
:::

::: lean def:tdis-comb
:::

Tarak ılımlıdır. @eq:tdis-weight gereğince $|\varphi(v)| \le C_n (1 + |v|^2)^{-n} q_{2n}(\varphi)$'dir. $B$ tersinir olmak üzere $L = B\mathbb{Z}^n$ ve bir $c > 0$ için $|Bk| \ge c|k|$ olduğundan, $(1 + |v|^2)^{-n}$'nin $L$ üzerinden toplamı sonludur. $|v| \le R$ olan $v$'ler üzerinden kısmi toplamlar $\mathcal{S}'(\mathbb{R}^n)$'de $\delta_L$'ye yakınsar.

::: theorem thm:tdis-comb (Tarağın dönüşümü) {lean="none: this library has only the comb of the integers, not that of a lattice in `ℝⁿ`"}
$L$, $\mathbb{R}^n$'de dual kafesi $L^*$ (@def:psum-lattice-dual) olan bir kafes olsun. O zaman şu geçerlidir:
$$ \hat \delta_L = \frac{1}{\operatorname{vol}(L)} \, \delta_{L^*} . $$ {#eq:tdis-comb-transform}
Özel olarak $\mathbb{Z}$'nin tarağı kendi dönüşümüdür ve $\mathcal{S}'(\mathbb{R})$'de şu geçerlidir:
$$ \sum_{k \in \mathbb{Z}} e^{2\pi i k x} = \sum_{k \in \mathbb{Z}} \delta_k . $$ {#eq:tdis-comb-series}
:::

::: proof
$\varphi \in \mathcal{S}(\mathbb{R}^n)$ olsun. @thm:psum-lattice teoremini $x = 0$'da, $\mathcal{S}(\mathbb{R}^n)$'de olan ve $\hat f(w) = \varphi(-w)$ eşitliğini sağlayan $f = \hat \varphi$'ye uygulayın. Bu şunu verir:
$$ \hat \delta_L(\varphi) = \sum_{v \in L} \hat \varphi(v) = \frac{1}{\operatorname{vol}(L)} \sum_{w \in L^*} \varphi(-w) = \frac{1}{\operatorname{vol}(L)} \, \delta_{L^*}(\varphi) , $$
çünkü $-L^* = L^*$'dir. $\mathbb{Z}$ kafesinin hacmi $1$'dir ve kendi dualidir. @prop:tdis-delta-transform önermesinin 1. maddesi gereğince $\sum_{|k| \le N} \delta_k$'nin dönüşümü $\sum_{|k| \le N} e^{2\pi i k \xi}$'dir. @thm:tdis-isomorphism teoreminin 2. maddesi gereğince bu dönüşümler $\hat \delta_{\mathbb{Z}} = \delta_{\mathbb{Z}}$'ye yakınsar.
:::

@fig:tdis-comb içindeki resim $\operatorname{vol}(L) = 2$ olan bir durumu gösteriyor.

::: figure fig:tdis-comb {fig=n8-tdis-comb width=0.95}
Solda: her çift tam sayıda bir birim kütleyle, $2\mathbb{Z}$ kafesinin tarağı. Sağda: bunun dönüşümü; her noktada $\frac12$ kütlesiyle, $\frac12 \mathbb{Z}$'nin tarağı.
:::

N7, @eq:tdis-comb-series serisini $2\pi$ periyodu için ispatsız ifade etti. $x \mapsto \frac{x}{2\pi}$ değişken değişikliği, yani @prop:tdis-operations önermesinin 4. maddesi, $\delta_k$'yi $2\pi \delta_{2\pi k}$'ye dönüştürür. Demek ki @eq:tdis-comb-series şu olur:
$$ \frac{1}{2\pi} \sum_{k \in \mathbb{Z}} e^{ikx} = \sum_{k \in \mathbb{Z}} \delta_{2\pi k} , $$ {#eq:tdis-comb-angle}
bu da o ifadedir (@eq:lcvx-comb); üstelik yakınsama $\mathcal{S}'(\mathbb{R})$'de bile geçerlidir. Terimlerinin mutlak değeri $1$ olduğundan seri hiçbir $x$ noktasında yakınsamaz. @fig:tdis-delta içindeki resim iki kısmi toplamı gösteriyor.

::: figure fig:tdis-delta {fig=n8-tdis-delta width=0.95}
$[-1.5, 1.5]$ üzerinde, $N = 2$ (kesikli çizgi) ve $N = 8$ (düz çizgi) için tarağın $\sum_{|k| \le N} e^{2\pi i k x}$ kısmi toplamları. Tam sayılardaki tepelerin yükseklikleri $2N + 1 = 5$ ve $17$'dir. Aralarında toplamlar salınır ve $0$'a yakınsamaz, ama bir test fonksiyonuyla çarpımlarının integralleri orada $0$'a yakınsar.
:::

$L = a\mathbb{Z}$ için @eq:tdis-comb-transform, $\sum_k \hat \varphi(ak) = \frac1a \sum_k \varphi(\frac ka)$ olduğunu söyler.

::: algorithm alg:tdis-comb (Tarak formülünün iki tarafı)
1. girdi: $\varphi$ ve $\hat \varphi$, bir $a > 0$ aralığı ve bir $n$ sayısı
2. $\ell = 0$ ve $r = 0$ olsun
3. $k = -n, \dots, n$ için $\ell$'ye $\hat \varphi(ak)$'yi, $r$'ye $\frac1a \varphi(\frac ka)$'yı ekleyin
4. $\ell$ ve $r$'yi döndürün
:::

```go file=examples/N8/tempered/tempered.go region=comb
for k := -n; k <= n; k++ {
    left += phihat(a * float64(k))
    right += phi(float64(k)/a) / a
}
return left, right
```

$\varphi(x) = e^{-\pi x^2}$ ve $a = 1$ için iki taraf da $\vartheta(1) = 1.0864348$, yani Kısım 7.4'teki teta fonksiyonunun değeridir. $a = \frac12$ için ikisi de $2.0000139$'dur.

## Periyodik distribüsyonlar

::: definition def:tdis-periodic (Periyodik distribüsyon) {lean="none: Mathlib has no translations of tempered distributions"}
$\mathbb{R}$ üzerinde bir **periyodik distribüsyon** (periodic distribution), her $\varphi \in C_c^\infty(\mathbb{R})$ için $T(\varphi(\cdot + 1)) = T(\varphi)$ olan bir $T \in \mathcal{D}'(\mathbb{R})$ distribüsyonudur.
:::

Periyodu $1$ olan ve $[0, 1]$ üzerinde integrallenebilen her fonksiyon bir örnektir, $\delta_{\mathbb{Z}}$ de öyledir. Bir fonksiyonun Fourier katsayıları $[0, 1]$ üzerinde integrallerdir. $[0, 1]$'in gösterge fonksiyonu bir test fonksiyonu değildir, bu yüzden pürüzsüz biçimde keseriz. $\psi \ge 0$ ve $[0, 1]$ üzerinde $\psi > 0$ olan bir $\psi \in C_c^\infty(\mathbb{R})$ alın. O zaman $\Psi(x) = \sum_k \psi(x + k)$ pürüzsüz ve pozitiftir, periyodu da $1$'dir. Demek ki şu geçerlidir:
$$ \eta = \psi / \Psi \in C_c^\infty(\mathbb{R}) , \qquad \sum_{k \in \mathbb{Z}} \eta(x + k) = 1 \quad \text{her nokta için: } x . $$ {#eq:tdis-eta}
$T$'nin katsayılarını şöyle tanımlarız:
$$ c_n(T) = T\big( \eta(x) \, e^{-2\pi i n x} \big) , \qquad n \in \mathbb{Z} . $$ {#eq:tdis-coefficients}
Bir $F$ fonksiyonu için bu, $\int_{\mathbb{R}} F \eta e^{-2\pi i n x} \, dx = \int_0^1 F(x) \, e^{-2\pi i n x} \sum_k \eta(x + k) \, dx$, yani alışılmış katsayıdır.

::: proposition prop:tdis-periodic (Periyodik distribüsyonların Fourier serileri) {lean="none: Mathlib has no periodic distributions and no Fourier series of distributions"}
1. $T$ bir periyodik distribüsyon olsun. O zaman $T$ ılımlıdır, $c_n(T)$ sayıları $\eta$'nın seçimine bağlı değildir ve öyle $C$ ve $m$ vardır ki her $n$ için $|c_n(T)| \le C (1 + |n|)^m$ olur. $\mathcal{S}'(\mathbb{R})$'de şunlar geçerlidir:
$$ T = \sum_{n \in \mathbb{Z}} c_n(T) \, e^{2\pi i n x} , \qquad \hat T = \sum_{n \in \mathbb{Z}} c_n(T) \, \delta_n . $$ {#eq:tdis-periodic-series}
2. $(c_n)$, bir $C$ ve bir $m$ için $|c_n| \le C (1 + |n|)^m$ olan sayılar olsun. O zaman $\sum_n c_n e^{2\pi i n x}$, $\mathcal{S}'(\mathbb{R})$'de, katsayıları $c_n$ olan bir periyodik distribüsyona yakınsar.
:::

::: proof
Madde 1. $\varphi \in \mathcal{S}(\mathbb{R})$ için $P\varphi(x) = \sum_k \varphi(x + k)$ olsun. @eq:tdis-weight gereğince seri ve onun bütün türevleri sınırlı kümeler üzerinde düzgün yakınsar ve $M = \max(2, j)$ ile $\sup |(P\varphi)^{(j)}| \le C_j \, q_{M}(\varphi)$ olur. $\varphi \in C_c^\infty(\mathbb{R})$ için @eq:tdis-eta ve periyodiklik şunu verir:
$$ T(\varphi) = \sum_k T\big( \eta(\cdot + k) \, \varphi \big) = \sum_k T\big( \eta \, \varphi(\cdot - k) \big) = T(\eta \, P\varphi) , $$ {#eq:tdis-unfold}
burada yalnızca sonlu sayıda terim $0$'dan farklıdır. $K$, $\eta$'nın desteği olsun. $T$ bir distribüsyon olduğundan, $C$ ve $m$ yalnızca bu $K$ kümesine ait olmak üzere, $|T(\eta P \varphi)| \le C p_m(\eta P \varphi) \le C' q_{m + 2}(\varphi)$ olur. Demek ki $\varphi \mapsto T(\eta P\varphi)$, $C_c^\infty(\mathbb{R})$ üzerinde $T$ ile çakışan bir ılımlı distribüsyondur. Onun için de $T$ yazarız.

$\eta_1$, $\eta$ ile aynı özellikleri taşıyorsa @eq:tdis-unfold içinde $\varphi = \eta_1 e^{-2\pi i n x}$ alın. O zaman $P\varphi = e^{-2\pi i n x}$, dolayısıyla $T(\eta_1 e^{-2\pi i n x}) = T(\eta e^{-2\pi i n x})$ olur. $\eta e^{-2\pi i n x}$'in $m$ türevi en çok $C''(1 + |n|)^m$'dir ve bu, $c_n(T)$'yi sınırlar. Poisson toplama formülü (@thm:psum-poisson) gereğince $P\varphi(x) = \sum_n \hat \varphi(n) e^{2\pi i n x}$'tir. $\hat \varphi \in \mathcal{S}(\mathbb{R})$ olduğundan bu seri bütün türevleriyle birlikte düzgün yakınsar. Demek ki şu geçerlidir:
$$ T(\varphi) = T(\eta P\varphi) = \sum_n \hat \varphi(n) \, c_{-n}(T) = \sum_n c_n(T) \, \hat \varphi(-n) = \sum_n c_n(T) \int e^{2\pi i n x} \varphi(x) \, dx . $$
Bu, @eq:tdis-periodic-series içindeki birinci seridir. İkincisi, @thm:tdis-isomorphism ve @prop:tdis-delta-transform gereğince onun dönüşümüdür.

Madde 2. $\varphi$'nin azalması gereğince $U(\varphi) = \sum_n c_n \varphi(n)$ bir ılımlı distribüsyondur ve kısmi toplamlarının limitidir. @thm:tdis-isomorphism gereğince $\sum_n c_n e^{2\pi i n x}$'in kısmi toplamları $T = \check U$'ya yakınsar ve her biri periyodiktir. Demek ki $T$ periyodiktir. $\eta e^{-2\pi i n x}$ ile eşleşme $c_n(T) = \sum_k c_k \int_0^1 e^{2\pi i (k - n) x} \, dx = c_n$ verir.
:::

Bölüm 2 ve 3'te katsayıların küçük olması gerekiyordu. Burada polinom hızıyla büyüyen her dizinin bir toplamı vardır ve terim terim türev almak, $c_n(T') = 2\pi i n \, c_n(T)$ ile, her zaman yapılabilir.

::: example ex:tdis-sawtooth (Bir testere dişinin türevi)
$F$'nin periyodu $1$ olsun ve $0 < x < 1$ için $F(x) = \frac12 - x$ olsun. Her tam sayıda $1$ kadar sıçrar, dolayısıyla $F' = \delta_{\mathbb{Z}} - 1$'dir. @eq:tdis-comb-series gereğince $F'$'nün katsayıları $n \ne 0$ için $c_n = 1$ ve $c_0 = 0$'dır. Demek ki $n \ne 0$ için $c_n(F) = \frac{1}{2\pi i n}$'dir. $F$'nin $[0, 1]$ üzerindeki integrali $0$'dır, dolayısıyla $c_0(F) = 0$'dır ve $F$'nin Fourier serisini hiç kısmi integrasyon yapmadan elde etmiş oluruz.
:::

::: check chk:tdis-comb
1. $\mathbb{Z}$'nin tarağının $\frac12$ kadar ötelenmiş hâlinin dönüşümü nedir?
2. $T = \delta_{\mathbb{Z}}'$ için $c_n(T)$'yi hesaplayın.
3. $\sum_{n \ge 0} 2^n \, e^{2\pi i n x}$ bir periyodik distribüsyonun Fourier serisi midir?
:::
