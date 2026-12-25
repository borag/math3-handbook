---
title: "İstisnai sıfırlar seyrektir"
source: content/T3-analytic-number-theory/06-zero-free-regions/06-anzr-rare.md
source_hash: "81c85b3d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir modül için en çok bir istisnai sıfır vardır. Her modül için bir tane olabilir mi? İki gerçek karakterle yapılan ispatta modüllerin eşit olması gerekmedi.

## İki modül

::: theorem thm:anzr-landau (Landau)
$q_1$ modülünde $\chi_1$ ve $q_2$ modülünde $\chi_2$, $q_1, q_2 > 1$ olmak üzere, birbirinden farklı gerçek ilkel karakterler olsun. $\beta_1$, $L(s, \chi_1)$'in bir gerçek sıfırı ve $\beta_2$, $L(s, \chi_2)$'nin bir gerçek sıfırı olsun. O zaman @def:anzr-exceptional tanımındaki $c$ sabitiyle
$$ \min(\beta_1, \beta_2) \le 1 - \frac{c}{\log(q_1 q_2)} . $$ {#eq:anzr-landau}
:::

::: proof
$l = \log(q_1 q_2)$ ve $\delta = \frac{1}{24 C_1 l}$ olsun ve her iki sıfırın da $1 - \frac{\delta}{20} = 1 - \frac cl$'den büyük olduğunu varsayalım. $\chi_1$ ve $\chi_2$ ilkel karakterleri farklı olduğundan, @lem:anzr-two-characters gereğince $q_1 q_2$ modülündeki $\chi_1 \chi_2$ karakteri esas karakter değildir. $\zeta$ için @eq:anzr-pole sınırını, üç karakter için de $1 + \delta$ noktasında @eq:anzr-one-sided-l sınırını kullanın. $\beta_1$ ve $\beta_2$'yi tutun. Üç hata birlikte şudur:
$$ C_1 \big( \log 2q_1 + \log 2q_2 + \log 2 q_1 q_2 \big) = C_1 (2l + 3 \log 2) \le 3 C_1 l = \frac{1}{8\delta} , $$
çünkü $q_1 q_2 \ge 3 \cdot 4$, $l > 3 \log 2$ verir. Demek ki @eq:anzr-two-characters, $0 \le \frac1\delta \big( 1 - \frac{2}{1.05} + \frac18 \big)$ der. Bu yanlıştır, çünkü $\frac{2}{1.05} > 1.9$'dur.
:::

::: example ex:anzr-landau (67 ve 163 modülleri)
$\chi_{-67}$ ve $\chi_{-163}$'ü alın. Çarpımları, $D = 67 \cdot 163 = 10921$ ile $\chi_D$'dir. Tabloda $-\frac{\zeta'}{\zeta}(\sigma)$, üç $-\frac{L'}{L}(\sigma, \chi)$ sayısı ve dördünün toplamı vardır.

| $\sigma$ | $\zeta$ | $\chi_{-67}$ | $\chi_{-163}$ | $\chi_{10921}$ | toplam |
|---|---|---|---|---|---|
| $1.1$ | $9.441$ | $-0.701$ | $-1.765$ | $1.372$ | $8.347$ |
| $1.01$ | $99.425$ | $-0.665$ | $-2.124$ | $1.505$ | $98.141$ |

$L(s, \chi_{-67})$'nin $0.999$'daki bir sıfırı son satıra $-\frac{1}{0.011} = -91$ eklerdi. Her iki fonksiyonun $0.999$'daki sıfırları $-182$ eklerdi ve öbür pozitif terimler bunu karşılayamayacak kadar küçüktür.
:::

$1$'in yakınındaki bir gerçek sıfır, öbür gerçek ilkel karakterlerin gerçek sıfırlarını uzağa iter (@fig:anzr-repulsion). Bu etkiye *itme* denir ve Kısım 8.3 onun üzerine kurulur.

::: figure fig:anzr-repulsion {fig=t3-anzr-repulsion width=0.6}
İki gerçek sıfır ve Landau'nun sınırı. Eksenler $1 - \beta_1$ ve $1 - \beta_2$'yi $\frac{c}{\log(q_1 q_2)}$ birimiyle gösterir. Gölgeli kare yasaktır: iki sıfırdan biri $1$'e yakın olabilir, ama ikisi birden olamaz.
:::

## Q'ya kadar bütün modüller

::: theorem thm:anzr-page (Page)
$Q \ge 3$ olsun. Modülü $q \le Q$ olan bütün ilkel $\chi$ karakterleri arasında, $L(s, \chi)$ fonksiyonunun şu koşulu sağlayan bir gerçek $\beta$ sıfırı olan en çok bir karakter vardır:
$$ \beta > 1 - \frac{c}{2 \log Q} . $$ {#eq:anzr-page}
Böyle bir karakter varsa $\chi$ gerçektir, sıfır basittir ve $L(s, \chi)$'nin başka hiçbir gerçek sıfırı @eq:anzr-page koşulunu sağlamaz. Burada $c$, @def:anzr-exceptional tanımındaki sabittir, dolayısıyla Page'in sabiti $\frac c2$'dir.
:::

::: proof
$1 < q \le Q$ olsun. $2q \le 2Q < Q^2$ olduğundan $\frac{c}{2 \log Q} < \frac{c}{\log 2q}$'dur. Demek ki @eq:anzr-page içindeki gibi bir sıfır, $q$ modülü için @thm:anzr-characters teoreminin bölgesindedir. Buradan $\chi$ gerçektir, sıfır da basittir ve $L(s, \chi)$'nin bu bölgedeki biricik sıfırıdır. $q = 1$ için fonksiyon, bölgede gerçek sıfırı olmayan $\zeta(s)$'dir. $q_1$ ve $q_2$ modüllerinde iki farklı karakterin böyle sıfırları olduğunu varsayalım. @thm:anzr-landau gereğince bunlardan biri en çok $1 - \frac{c}{\log(q_1 q_2)} \le 1 - \frac{c}{2 \log Q}$'dur, çünkü $q_1 q_2 \le Q^2$'dir. Bu bir çelişkidir.
:::

Demek ki $Q$'ya kadar bütün modüller üzerine bir teoremde en çok bir kötü ilkel karakter vardır. O zaman kötü modüller, onun $q_1$ modülünün katlarıdır. Yeterince küçük bir sabitle, istisnai bir ilkel karakterin her modülü bir öncekinin verilen bir kuvvetinden büyüktür (@exr:anzr-powers). $q_1$'in büyük olduğunu görmek için tek bir sıfır için bir sınır gerekir.

::: check chk:anzr-rare
1. İki farklı $q_1$ ve $q_2$ modülünün ikisi de aynı ilkel karakter yüzünden istisnai olabilir mi?
2. Page teoremi neden $c$'den küçük bir sabit gerektirir?
:::
