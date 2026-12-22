---
title: Kararlı eşlemeler
source: content/D1-discrete-mathematics/12-matchings/05-stable-matchings.md
source_hash: "f10b9880"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şimdiye kadarki problemlerde bir ayrıt ya izinlidir ya da değildir. Gerçek problemlerin çoğunda iki tarafın da tercihleri vardır. Genç doktorlar hastaneleri, hastaneler de doktorları sıralar. Birbirini kendilerine düşen eşlere tercih eden bir çift de plandan ayrılabilir. Bu kısım, hiçbir çiftin bozamayacağı bir eşleme bulur.

## Tercihler ve engelleyen çiftler

$n$ [teklif eden]{.idx} ve $n$ [teklif alan]{.idx} vardır. Her teklif edenin, bütün teklif alanları en iyiden başlayarak katı bir tercih sırasıyla gösteren bir listesi vardır. Her teklif alanın da bütün teklif edenleri gösteren böyle bir listesi vardır. Burada bir eşleme, $K_{n,n}$ çizgesinin bir mükemmel eşlemesidir: her teklif edene bir teklif alan, her teklif alana bir teklif eden düşer.

Birbirinin eşi olmayan bir $p$ teklif edeni ile bir $r$ teklif alanından oluşan $(p, r)$ çifti, $p$ kendi eşi yerine $r$'yi ve $r$ da kendi eşi yerine $p$'yi tercih ediyorsa, bir eşlemenin [engelleyen çift]{.idx}i olur.

::: definition def:stable-matching (Kararlı eşleme)
Teklif edenlerin teklif alanlarla bir mükemmel eşlemesi, engelleyen çifti yoksa **kararlı eşleme** (stable matching) olur.
:::

::: lean def:stable-matching
:::

Üç teklif eden $A$, $B$, $C$ ile üç teklif alan $1$, $2$, $3$ için şu listeleri kullanırız. Listeler en iyiden başlar:
$$ A\colon 1, 2, 3 \qquad B\colon 1, 3, 2 \qquad C\colon 2, 3, 1 \qquad\qquad 1\colon B, A, C \qquad 2\colon A, C, B \qquad 3\colon C, B, A . $$
@fig:stable-blocking içindeki resim, $\{A1, B3, C2\}$ eşlemesini gösteriyor. Burada $A$ ve $C$ ilk tercihlerine kavuşmuştur, bu yüzden hiçbir engelleyen çiftte yer almazlar. Ama $B$, eşi $3$ yerine $1$'i tercih eder ve $1$ de eşi $A$ yerine $B$'yi tercih eder. Yani $(B, 1)$ bir engelleyen çifttir ve eşleme kararlı değildir.

::: figure fig:stable-blocking {fig=d1-stable-blocking width=0.5}
Solda listeleriyle üç teklif eden, sağda listeleriyle üç teklif alan ve $\{A1, B3, C2\}$ eşlemesi. Kesikli çizgiyle gösterilen $(B, 1)$ çifti eşlemeyi engeller: $B$, $3$ yerine $1$'i tercih eder ve $1$, $A$ yerine $B$'yi tercih eder.
:::

$n!$ tane mükemmel eşleme vardır, bu yüzden hepsini denetlemek büyük $n$ için çok yavaştır. Gale ve Shapley 1962'de hızlı bir algoritma ve onunla birlikte kararlı bir eşlemenin her zaman var olduğunun ispatını buldu [@gale1962].

## Gale ve Shapley algoritması

::: algorithm alg:gale-shapley (Gale ve Shapley, teklif edenler teklif eder)
1. bütün teklif edenler serbest olsun ve hiçbir teklif alan bir teklif tutmasın
2. serbest bir $p$ teklif edeni oldukça:
3. $\quad$ $p$, listesinde henüz teklif etmediği en iyi $r$ teklif alanına teklif eder
4. $\quad$ $r$ hiçbir teklif tutmuyorsa $r$, $p$'yi tutar
5. $\quad$ değilse ve $r$, tuttuğu $q$ teklif edeni yerine $p$'yi tercih ediyorsa $r$, $p$'yi tutar ve $q$'yu reddeder; $q$ yeniden serbest olur
6. $\quad$ değilse $r$, $p$'yi reddeder
7. $r$'nin $p$'yi tuttuğu $(p, r)$ çiftlerini döndürün
:::

::: lean alg:gale-shapley
:::

Bir teklif alan hiçbir teklifi kesin olarak kabul etmez. O ana kadarki en iyi teklifi tutar ve onu sonra bırakabilir. Bu nedenle yönteme [ertelenmiş kabul]{.idx} da denir. @fig:gale-shapley-rounds içindeki resim, yöntemi yukarıdaki listelerde, her turda bütün serbest teklif edenler aynı anda teklif ederek çalıştırıyor. 1. turda $A$ ve $B$, $1$'e; $C$ ise $2$'ye teklif eder. Teklif alan $1$, $B$'yi tercih eder, bu yüzden $B$'yi tutar ve $A$'yı reddeder. 2. turda $A$, $2$'ye teklif eder ve $2$, $A$'yı $C$'ye tercih eder, bu yüzden $C$ yeniden serbest olur. 3. turda $C$, $3$'e teklif eder ve bütün teklif edenler tutulmuş olur.

::: figure fig:gale-shapley-rounds {fig=d1-gale-shapley-rounds width=1.0}
Gale ve Shapley algoritmasının üç turu. Renkli ok, teklif alanın tuttuğu bir teklifi; kesikli gri ok, reddettiği bir teklifi gösterir. İnce çizgiler önceki turlardan tutulan tekliflerdir. Sonuç $\{A2, B1, C3\}$ olur.
:::

$\{A2, B1, C3\}$ sonucu kararlıdır. $B$ ilk tercihine kavuşmuştur, bu yüzden hiçbir engelleyen çiftte yer almaz. $A$, $2$ yerine $1$'i tercih eder ama $1$, eşi $B$'yi $A$'ya tercih eder. $C$, $3$ yerine $2$'yi tercih eder ama $2$, eşi $A$'yı $C$'ye tercih eder.

::: theorem thm:gale-shapley (Gale-Shapley teoremi) {lean="none: needs the bound on the number of proposals and the stability of the output of `matchGaleShapley`; the proof is long"}
Bütün tercih listeleri için @alg:gale-shapley en çok $n^2$ teklifte durur ve kararlı bir eşleme döndürür. Yani kararlı bir eşleme her zaman vardır.
:::

::: proof
Bir teklif eden her teklif alana en çok bir kez teklif eder, bu yüzden en çok $n^2$ teklif vardır ve algoritma durur.

Bir teklif alan bir teklifi tuttuktan sonra sonuna kadar bir teklif tutar ve her değişiklik ona tercih ettiği bir teklif edeni verir. Serbest bir $p$ teklif edeninin $n$ teklif alanın hepsine teklif etmiş olduğunu varsayalım. O zaman $n$ teklif alanın hepsi, birbirinden farklı $n$ teklif edenden gelen teklifleri tutar ve $p$ bunların arasında değildir. Yalnızca $n$ teklif eden vardır, bu yüzden bu imkânsızdır. Demek ki serbest bir teklif edenin listesinde her zaman teklif etmediği bir teklif alan kalır ve algoritma ancak bütün teklif edenler tutulduğunda durur. O zaman sonuç bir mükemmel eşlemedir.

$p$'nin eşi $r'$, $r$'nin eşi $p'$ olmak üzere $(p, r)$ çiftinin sonucu engellediğini varsayalım. $p$, $r$'yi $r'$'ye tercih ettiği için $r$'ye $r'$'den önce teklif etmiştir. Demek ki $r$, $p$'yi hemen ya da sonra, $p$'ye tercih ettiği bir teklif eden uğruna reddetmiştir. Bundan sonra $r$ yalnızca daha iyi teklifleri tutmuştur, bu yüzden $r$, $p'$'yi $p$'ye tercih eder. Bu, $(p, r)$ seçimiyle çelişir. Demek ki sonuç kararlıdır.
:::

`examples/D1/galeshapley` içinde `Match` fonksiyonu, serbest teklif edenlerin `free` yığıtını tutar. `rank` dizisi, her teklif edenin her teklif alanın listesindeki yerini verir, bu yüzden her teklif sabit zaman alır. `next` dizisi her teklif edenin listesinde sıradaki teklifin yerini, `holds` bir teklif alanın tuttuğu teklif edeni, `partner` ise bir teklif edeni tutan teklif alanı verir:

```go file=examples/D1/galeshapley/galeshapley.go region=propose
for len(free) > 0 {
    p := free[len(free)-1]
    free = free[:len(free)-1]
    r := prop[p][next[p]]
    next[p]++
    switch q := holds[r]; {
    case q < 0: // r is free and holds p
        holds[r], partner[p] = p, r
    case rank[r][p] < rank[r][q]: // r prefers p, and q is free again
        holds[r], partner[p], partner[q] = p, r, -1
        free = append(free, q)
    default: // r rejects p
        free = append(free, p)
    }
}
```

Serbest teklif edenlerin teklif etme sırası sonucu değiştirmez. Aslında her teklif eden, herhangi bir kararlı eşlemede sahip olabileceği en iyi eşi, her teklif alan ise en kötü eşi alır (@exr:match-gs-optimal). Teklif eden taraf avantajlıdır.

::: pitfall pit:match-roommates (Tek bir insan kümesinin kararlı bir eşlemesi olmayabilir)
İspat iki taraf kullanır. Tek bir insan kümesi çiftlere ayrılacaksa, kararlı bir eşleme var olmayabilir. $a$, $b$, $c$, $d$ dört kişi olsun. Listeler $a\colon b, c, d$ ve $b\colon c, a, d$ ve $c\colon a, b, d$ olsun, $d$'nin listesi herhangi bir liste olsun. $d$'nin eşi $a$, $b$, $c$'den biridir, örneğin $c$. O zaman $c$, $b$'yi $d$'ye tercih eder ve $b$, $c$'yi eşi $a$'ya tercih eder. Öbür iki durum, adların döngüsel olarak değiştirilmesi farkıyla aynıdır. Bu, [kararlı oda arkadaşları problemi]{.idx}dir.
:::

Hastaneler ve doktorlar bu yöntemi kullanır. Roth 1984'te, Amerika Birleşik Devletleri'nde 1952'den beri genç doktorları hastanelerle eşleştirmek için kullanılan yöntemin, hastanelerin teklif eden olduğu bu algoritmayla aynı eşlemeyi verdiğini gösterdi [@roth1984]. Roth ve Shapley, bu teori ve kullanımı için 2012'de Nobel Anma Ekonomi Bilimleri Ödülü'nü aldı [@nobel2012].

::: check chk:match-stable
1. @fig:stable-blocking içindeki listeler için $\{A1, B2, C3\}$ eşlemesinin bütün engelleyen çiftlerini bulun.
2. Bütün teklif edenlerin ilk tercihleri birbirinden farklıysa algoritmanın $n$ teklifte durduğunu gösterin.
3. Teklif edenlerin listeleri $p\colon r, s$ ve $q\colon s, r$, teklif alanların listeleri $r\colon q, p$ ve $s\colon p, q$ olsun. İki kararlı eşlemeyi ve @alg:gale-shapley algoritmasının döndürdüğü eşlemeyi bulun.
:::
