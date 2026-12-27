---
title: "Bir diyagramın doldurmaları"
source: content/A8-representations-of-finite-groups/09-young-tableaux/01-ytab-opening.md
source_hash: "bf4accc3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 8, $S_n$'nin indirgenemez karakterlerini adlandırdı, ama onlar için bir modül kurmadı. Aşikâr karakter, işaret ve $\pi - 1$ standart karakteri bildiğimiz modüllerden gelir. $\chi^{(2, 2)}$ için @exr:symr-column-sums, bir doldurmanın sütunları üzerinden alınan işaretli toplamlarla $M^{(2, 2)}$'nin içinde bir modül buldu. Bu bölüm aynısını her bölüntü için yapar. İlk adım, doldurmaları ve taşıdıkları grupları adlandırmaktır.

## Tablolar

$\lambda$, $n$'nin bir bölüntüsü olsun; onu Young diyagramıyla (@def:symr-young-diagram) özdeşleştiririz.

::: definition def:ytab-tableau (Young tablosu)
$\lambda$'nın diyagramının, her kutuda bir sayı olmak üzere, $1, \dots, n$ sayılarıyla bir doldurmasına şekli $\lambda$ olan bir **Young tablosu** (Young tableau) denir. $(i, j)$ kutusundaki sayı için $t(i, j)$ yazarız.
:::

::: lean def:ytab-tableau
:::

Demek ki bir Young tablosu, kutulardan $\{1, \dots, n\}$'ye birebir örten bir dönüşümdür ve her şekil için bunlardan $n!$ tane vardır. Bunlar @def:symr-tabloid tanımındaki doldurmalardır. $S_n$ grubu onların üzerinde etki eder: $\sigma t$, $(\sigma t)(i, j) = \sigma(t(i, j))$ olan tablodur. Bu etki serbest ve geçişlidir; dolayısıyla aynı şekle sahip $t$ ve $s$ tabloları için $s = \sigma t$ olan tek bir $\sigma$ vardır.

::: definition def:ytab-standard (Standart Young tablosu)
Sayıları her satır boyunca soldan sağa ve her sütun boyunca yukarıdan aşağıya artan bir Young tablosuna **standart Young tablosu** (standard Young tableau) denir.
:::

::: lean def:ytab-standard
:::

Standart bir tabloda $1$ sayısı $(1, 1)$ kutusunda, $n$ sayısı ise hem satırının hem sütununun sonundaki bir kutudadır. Şekli $\lambda$ olan standart tablolar, @sec:symr-lattice kısmının, Young kafesinde $\lambda$'ya giden yollarla eşleştirdiği doldurmalardır. Demek ki sayıları $f^\lambda$'dır. $(3, 2)$ için @fig:ytab-opening içindeki beş standart tablonun satırları şunlardır:
$$ 123|45, \quad 124|35, \quad 125|34, \quad 134|25, \quad 135|24 , $$
burada bir çizgi satırları ayırır. $(n)$ ve $(1^n)$ için tek bir standart tablo vardır; $(n - 1, 1)$ için ise ikinci satırdaki $k \ge 2$ sayısının her seçimine bir tane olmak üzere $n - 1$ tane vardır.

## Satır ve sütun grupları

Bir $t$ tablosu $\{1, \dots, n\}$'yi iki yolla parçalara ayırır: satırlarının sayı kümelerine ve sütunlarının sayı kümelerine.

::: definition def:ytab-row-column-groups (Satır grubu ve sütun grubu)
$t$ bir Young tablosu olsun. $R_t$ satır grubu, $t$'nin her satırının sayı kümesini kendi üzerine götüren $\sigma \in S_n$ permütasyonlarının grubudur. $C_t$ sütun grubu, $t$'nin her sütununun sayı kümesini kendi üzerine götüren permütasyonların grubudur.
:::

::: lean def:ytab-row-column-groups
:::

$t_0$, $1, \dots, n$ sayılarının satırlar boyunca sırayla yazıldığı tablo olsun. O zaman $R_{t_0}$, @def:symr-young-subgroup tanımındaki $S_\lambda$ Young alt grubudur. Genel olarak $R_t \cong S_{\lambda_1} \times S_{\lambda_2} \times \cdots$ ve $C_t \cong S_{\lambda'_1} \times S_{\lambda'_2} \times \cdots$ olur. Üç olgu tekrar tekrar kullanılır.

1. $\sigma \in S_n$ için $R_{\sigma t} = \sigma R_t \sigma^{-1}$ ve $C_{\sigma t} = \sigma C_t \sigma^{-1}$ olur. Gerçekten, $\sigma t$'nin satırları, $t$'nin satırlarının $\sigma$ altındaki görüntüleridir.
2. $R_t \cap C_t = 1$. İki grupta da bulunan bir permütasyon her sayıyı kendi satırında ve kendi sütununda, yani kendi kutusunda tutar.
3. @def:symr-tabloid tanımındaki $\{t\}$ tabloidinin sabitleyeni $R_t$'dir: $\sigma\{t\} = \{t\}$ ancak ve ancak $\sigma \in R_t$ ise geçerlidir.

Örneğin $t = 124|35$ olsun. O zaman $R_t$, $\{1, 2, 4\}$ ve $\{3, 5\}$ kümelerini kendi içlerinde permüte eder, dolayısıyla $|R_t| = 3! \cdot 2! = 12$ olur. $t$'nin sütunları $\{1, 3\}$, $\{2, 5\}$ ve $\{4\}$'tür, dolayısıyla $C_t = \{1, (1\ 3), (2\ 5), (1\ 3)(2\ 5)\}$ olur.

## Standart tabloları listeleme

Young kafesinin yolları, standart tabloları listeleyen bir program verir. $1, 2, \dots, n$ sayılarını sırayla yerleştirin. Her adımda o ana kadar doldurulan kutular bir diyagram oluşturur ve sıradaki sayı, bir satırı üstündeki satırı geçmeyecek biçimde uzatan bir kutuya girer.

::: algorithm alg:ytab-standard (Bir şeklin standart Young tabloları)
Girdi: $n$'nin bir $\lambda$ bölüntüsü. Çıktı: şekli $\lambda$ olan bütün standart Young tabloları.

1. Boş satırlarla başlayın ve $k = 1$ alın.
2. $k > n$ ise tabloyu kaydedin. Değilse, $\lambda_i$'den az sayı içeren ve ya $i = 1$ olan ya da $i - 1$ numaralı satırı kendisinden uzun olan her $i$ satırı için: $k$'yi $i$ satırının sonuna ekleyin, $k + 1$ ile devam edin ve $k$'yi yeniden çıkarın.
:::

```go file=examples/A8/young/young.go region=standard
var place func(k int)
place = func(k int) {
    if k > n {
        c := make(Tableau, len(t))
        for i := range t {
            c[i] = append([]int(nil), t[i]...)
        }
        out = append(out, c)
        return
    }
    for i := range lam {
        if len(t[i]) < lam[i] && (i == 0 || len(t[i-1]) > len(t[i])) {
            t[i] = append(t[i], k)
            place(k + 1)
            t[i] = t[i][:len(t[i])-1]
        }
    }
}
place(1)
```

$i - 1$ satırı üzerindeki koşul, dolu kutuların bir diyagram olarak kalmasını sağlar, bu yüzden sütunlar artar. Sayılar artan sırayla eklendiği için satırlar da artar. Paketin testi, $n \le 8$ olan bütün $\lambda$'lar için tablo sayısının $f^\lambda$ olduğunu kontrol eder.

::: check chk:ytab-opening
1. Şekli $(2, 2, 1)$ olan standart tabloları listeleyin.
2. $t = 13|24$ olsun. $R_t$ ve $C_t$'yi bulun.
3. $t'$, $t$'nin köşegene göre yansıması, yani şekli $\lambda'$ olan bir tablo olmak üzere $C_t = R_{t'}$ olduğunu gösterin.
:::
