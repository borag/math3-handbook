---
title: "Karekökleri sayma"
source: content/A8-representations-of-finite-groups/10-frobenius-schur/04-fsi-square-roots.md
source_hash: "6ed04136"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kareköklerin sayısı

$g \in G$ için $r(g)$, $x^2 = g$ olan $x \in G$'lerin sayısı olsun. O zaman $r(1) - 1$, mertebesi $2$ olan elemanların sayısıdır. Frobenius ve Schur, göstergelerin $r$'yi verdiğini buldu [@frobeniusschur1906].

::: theorem thm:fsi-square-roots (Karekökleri sayma) {lean="none: the proof rests on the theorem that the Frobenius-Schur indicator gives the type, which is left to a later pass"}
Her $g \in G$ için
$$ r(g) = \sum_{\chi \in \operatorname{Irr}(G)} \nu(\chi)\,\chi(g). $$
:::

::: proof
$x^2 = g$ ise $(hxh^{-1})^2 = hgh^{-1}$ olur. Demek ki $h$ ile eşleme, $g$'nin kareköklerini $hgh^{-1}$'inkilere birebir ve örten olarak gönderir; $r$ de bir sınıf fonksiyonudur. @thm:chor-basis gereğince $r = \sum_\chi \langle r, \chi \rangle\chi$ olur. Her $x \in G$ tam olarak bir $g$'nin, yani $g = x^2$'nin kareköküdür. Demek ki
$$ \langle r, \chi \rangle = \frac{1}{|G|}\sum_{g \in G} r(g)\overline{\chi(g)} = \frac{1}{|G|}\sum_{x \in G}\overline{\chi(x^2)} = \overline{\nu(\chi)} . $$
@thm:fsi-indicator gereğince $\nu(\chi)$ bir tam sayıdır, dolayısıyla $\overline{\nu(\chi)} = \nu(\chi)$ olur.
:::

Teorem $g = 1$'de $r(1) = \sum_\chi \nu(\chi)\chi(1) \le \sum_\chi \chi(1)$ verir; eşitlik ancak ve ancak bütün tipler gerçekse geçerlidir.

$Q_8$ için göstergeler $1, 1, 1, 1, -1$'dir, dolayısıyla $r(1) = 1 + 1 + 1 + 1 - 2 = 2$ ve $r(-1) = 1 + 1 + 1 + 1 + 2 = 6$ olur. @fig:fsi-squares, $Q_8$'in kare alma dönüşümünü gösterir. $D_4$ için bütün göstergeler $1$'dir, dolayısıyla $r(1) = 1 + 1 + 1 + 1 + 2 = 6$ ve $r(r^2) = 4 - 2 = 2$ olur; $r^2$'nin karekökleri $r$ ve $r^3$'tür.

::: figure fig:fsi-squares {fig=a8-fsi-squares width=0.8}
$Q_8$'in kare alma dönüşümü: altı elemanın karesi $-1$, $\pm 1$'in karesi $1$'dir. Demek ki $r(1) = 2$, $r(-1) = 6$ ve öteki elemanlarda $r = 0$'dır.
:::

## Sayıyı kontrol etme

::: algorithm alg:fsi-count-roots (Karekökler ile göstergelerin karşılaştırılması)
Girdi: permütasyonlardan oluşan bir $G$ grubu, tablosu ve $\nu(\chi)$ göstergeleri. Çıktı: @thm:fsi-square-roots teoreminin her sınıfta kontrolü.

1. Her sınıf için $r = 0$ alın. Her $x \in G$ için $x^2$'yi hesaplayın ve bu, sınıfının temsilcisiyse o sınıfın $r$'sine $1$ ekleyin.
2. Her $C_t$ sınıfı için $\sum_\chi \nu(\chi)\chi(g_t)$'yi hesaplayın ve $r(g_t)$ ile karşılaştırın.
:::

```go file=examples/A8/indicator/indicator.go region=count-roots
for c := range cl.Rep {
    s := characters.Int(T[0][0].M, 0)
    for n, chi := range T {
        s = s.Add(chi[c].Scale(big.NewRat(nu[n], 1)))
    }
    if !characters.Equal(s, characters.Int(T[0][0].M, r[c])) {
        return fmt.Errorf("class %d: %d square roots, but the sum is %v", c, r[c], s.Reduce())
    }
}
```

Test, kitabın on bir grubu için her sınıfta uyum bulur. Örneğin $\mathrm{GL}_2(\mathbb{F}_3)$ için $r(1) = 14$'tür ve $\nu = 0$ olan satırlar, @sec:ctab-limits kısmındaki $\pm i\sqrt 2$ değerlerini alan iki satırdır.

## Simetrik grupta involüsyonlar

Kısım 8.6, $\sum_\lambda f^\lambda$'nın $n = 1, \dots, 5$ için $1, 2, 4, 10, 26$ olduğunu buldu; burada $f^\lambda$, Young kafesinde $\lambda$'ya giden yolların sayısıdır (@sec:symr-lattice). Bu kısım Bölüm 9'dan iki olgu kullanır. @cor:ytab-rational gereğince $S_n$'nin her indirgenemez karakteri, $\mathbb{Q}$ üzerindeki bir temsilin karakteridir. @cor:ytab-dimension gereğince $\chi^\lambda(1) = f^\lambda$'dır.

::: corollary cor:fsi-symmetric-involutions (İnvolüsyonlar ve Young kafesi) {lean="none: the proof rests on the theorem that the Frobenius-Schur indicator gives the type, which is left to a later pass"}
$\sigma^2 = 1$ olan $\sigma \in S_n$ permütasyonlarının sayısı $\sum_\lambda f^\lambda$'dır; toplam, $n$'nin $\lambda$ bölüntüleri üzerindendir.
:::

::: proof
$\mathbb{Q}$ üzerindeki bir temsil, gerçek matrislerle verilen bir temsildir. Demek ki her $\chi^\lambda$ gerçek tiplidir ve @thm:fsi-indicator gereğince $\nu(\chi^\lambda) = 1$'dir. @thm:fsi-square-roots, @thm:symr-irreducibles ve @cor:ytab-dimension gereğince $r(1) = \sum_\lambda \chi^\lambda(1) = \sum_\lambda f^\lambda$ olur.
:::

@exr:fsi-young-real, tipin gerçek olduğunu Bölüm 9'u kullanmadan ispatlar. $\sigma^2 = 1$ olan bir permütasyon ya $n$'yi sabit bırakır ya da $n$ ile öteki $n - 1$ noktadan birinin yerlerini değiştirir. Demek ki $a_n$ sayıları $a_n = a_{n-1} + (n - 1)a_{n-2}$ eşitliğini sağlar ve $n = 1, \dots, 8$ için $1, 2, 4, 10, 26, 76, 232, 764$'tür. @fig:fsi-involutions iki tarafı $n = 10$'a kadar karşılaştırır, testler ise $n \le 8$ için kontrol eder.

::: figure fig:fsi-involutions {fig=a8-fsi-involutions width=0.9}
$n = 1, \dots, 10$ için, logaritmik ölçekte, $n$ noktanın karesi $1$ olan permütasyonlarının sayısı (çubuklar) ve $\sum_\lambda f^\lambda$ (noktalar). İkisi de $1, 2, 4, 10, 26, 76, 232, 764, 2620, 9496$'dır.
:::

::: check chk:fsi-square-roots
1. @thm:fsi-square-roots teoremini kullanarak $S_3$'te mertebesi $2$ olan elemanların sayısını bulun.
2. $C_4$'ün her $g$ elemanı için $r(g)$'yi bulun ve dört karakterinin göstergeleriyle karşılaştırın.
3. $\sum_{g \in G} r(g) = |G|$ olduğunu gösterin.
:::
