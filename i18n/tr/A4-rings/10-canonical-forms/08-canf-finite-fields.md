---
title: Sonlu cisimler üzerinde
source: content/A4-rings/10-canonical-forms/08-canf-finite-fields.md
source_hash: "99e3f43f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sonlu bir cisim üzerinde her boyutta sonlu sayıda matris vardır, bu yüzden sonlu sayıda benzerlik sınıfı da vardır ve bunları sayabiliriz. @thm:canf-similarity sayımı değişmez çarpanlar listelerinin sayımına çevirir. Jordan, biçimini 1870'te $\mathbb{Z}/p$ cisimleri üzerindeki matrisler için, bu cisimler üzerindeki tersinir matrislerin gruplarını incelerken buldu.

$F$, $q$ elemanlı sonlu bir cisim olsun. Önce ikinci dereceden monik polinomları sayalım. Bunlardan $q^2$ tane vardır: $x^2 + bx + c$. İndirgenebilir olanlar $(x - a)^2$ biçimindekiler ($q$ tane) ve $a \neq b$ olmak üzere $(x - a)(x - b)$ biçimindekilerdir ($q(q - 1)/2$ tane). Böylece $F$ üzerinde
$$ q^2 - q - \frac{q(q - 1)}{2} = \frac{q^2 - q}{2} $$
tane ikinci dereceden monik indirgenemez polinom vardır.

::: proposition prop:canf-classes-gl2 (Sonlu bir cisim üzerinde 2 çarpı 2 matrislerin sınıfları)
$F$, $q$ elemanlı sonlu bir cisim olsun.

1. $F$ üzerinde $2 \times 2$ matrislerin $q^2 + q$ benzerlik sınıfı vardır. Bunlar dört tiptedir:

| Tip | Değişmez çarpanlar | Sınıf sayısı | Bir sınıftaki matris sayısı |
| --- | --- | --- | --- |
| skaler $aI$ | $x - a,\ x - a$ | $q$ | $1$ |
| tek blok $J_2(a)$ | $(x - a)^2$ | $q$ | $q^2 - 1$ |
| $a \neq b$ olan iki özdeğer | $(x - a)(x - b)$ | $q(q - 1)/2$ | $q(q + 1)$ |
| özdeğer yok | $f$, ikinci dereceden indirgenemez | $(q^2 - q)/2$ | $q(q - 1)$ |

2. $\mathrm{GL}_2(F)$ grubunun $q^2 - 1$ eşlenik sınıfı vardır. Bunlar, madde 1'deki sınıflardan $0$ özdeğeri olmayanlardır: $q - 1$ skaler sınıf, $J_2(a)$ tipinde $q - 1$ sınıf, iki özdeğerli $(q - 1)(q - 2)/2$ sınıf ve özdeğersiz $(q^2 - q)/2$ sınıf.
:::

::: proof
1. @thm:canf-similarity gereğince sınıflar, dereceleri toplamı $2$ olan ve her biri en az birinci dereceden monik polinomlardan oluşan $d_1 \mid \dots \mid d_s$ listelerine karşılık gelir. Ya $s = 2$ olur; o zaman $d_1 = x - a$, birinci dereceden $d_2$'yi böler, yani $d_2 = d_1$ olur. Ya da $s = 1$ olur ve $d_1$ ikinci dereceden herhangi bir monik polinomdur. İkinci dereceden polinomları yukarıdaki gibi ayırınca dört satır elde edilir ve $q + q + q(q - 1)/2 + (q^2 - q)/2 = q^2 + q$ bulunur.

Büyüklükler için, $\mathrm{GL}_2(F)$ matrisler üzerinde $S \cdot A = SAS^{-1}$ ile etki eder ve sınıflar yörüngelerdir. Yörünge-sabitleyen teoremi (@thm:act-orbit-stabilizer) gereğince bir sınıfın $\lvert \mathrm{GL}_2(F) \rvert / \lvert Z(A) \rvert$ elemanı vardır. Burada $Z(A) = \{ S : SA = AS \}$, $A$'nın $\mathrm{GL}_2(F)$ içindeki [[centralizer|merkezleyen]]idir ve $\lvert \mathrm{GL}_2(F) \rvert = (q^2 - 1)(q^2 - q)$ olur. Skaler bir matris her $S$ ile değişmelidir, bu yüzden sınıfının tek bir elemanı vardır. $A$ skaler olmasın. O zaman özvektör olmayan bir $v$ vardır ve $v, Av$ bir tabandır. $SA = AS$ ise $Sv = sv + tAv$ yazın. O zaman $S$ ile $sI + tA$, $v$ üzerinde aynıdır. $S(Av) = A(Sv)$ olduğundan $Av$ üzerinde de aynıdır. Demek ki $Z(A)$, tersinir $sI + tA$ matrislerinin kümesidir.

- $A = J_2(a)$ için $sI + tA$ üçgendir ve köşegeni $s + ta$ olur. Bu yüzden $q^2 - q$ tane $(s, t)$ çifti için tersinirdir. Sınıfın $q^2 - 1$ elemanı vardır.
- $a \neq b$ olan $A = \operatorname{diag}(a, b)$ için $sI + tA = \operatorname{diag}(s + ta, s + tb)$ olur. $(s, t) \mapsto (s + ta, s + tb)$ dönüşümü $F^2$ üzerinde birebir örtendir, bu yüzden $(q - 1)^2$ çift tersinir bir matris verir. Sınıfın $q(q + 1)$ elemanı vardır.
- $\chi_A = f$ indirgenemez ise ve $sI + tA$ tekilse, $0$ bu matrisin bir özdeğeridir. O zaman $f$'in bir $\mu$ kökü için $s + t\mu = 0$ olur. $\mu \notin F$ olduğundan bunun için $s = t = 0$ gerekir. Böylece $q^2 - 1$ çift tersinir bir matris verir ve sınıfın $q(q - 1)$ elemanı vardır.

2. İki tersinir matris, $\mathrm{GL}_2(F)$ içinde ancak ve ancak benzerse eşleniktir. Bir matris, ancak ve ancak $0$, $\chi_A$'nın kökü değilse tersinirdir. Bu, ilk iki satırdan $a = 0$ durumunu, üçüncü satırdan da $0 \in \{a, b\}$ olan çiftleri çıkarır. İkinci dereceden hiçbir indirgenemez $f$'in kökü $0$ değildir. Böylece sayı $2(q - 1) + (q - 1)(q - 2)/2 + (q^2 - q)/2 = q^2 - 1$ olur.
:::

Büyüklükler sayımı kontrol eder. $M_2(F)$ içinde sınıfların toplam eleman sayısı $q + q(q^2 - 1) + \frac{q(q-1)}{2} q(q + 1) + \frac{q^2 - q}{2} q(q - 1) = q^4$ olur. Bu, bütün $2 \times 2$ matrislerin sayısıdır.

::: example ex:canf-classes-f3 (Üç elemanlı cisim)
$q = 3$ için $2 \times 2$ matrislerin $12$ benzerlik sınıfı vardır. $3$ skaler sınıfın her birinde $1$ eleman vardır. $J_2(a)$ tipindeki $3$ sınıfın her birinde $8$ eleman vardır. İki özdeğerli $3$ sınıfın her birinde $12$ eleman vardır. Özdeğersiz $3$ sınıfın, yani $x^2 + 1$, $x^2 + x + 2$ ve $x^2 + 2x + 2$ için olanların, her birinde $6$ eleman vardır. Toplam $3 + 24 + 36 + 18 = 81 = 3^4$ eder. $\mathrm{GL}_2(\mathbb{Z}/3)$ grubunun $48$ elemanı $8$ sınıftadır ve büyüklükleri $1, 1, 8, 8, 12, 6, 6, 6$'dır. @fig:canf-gl2-classes içindeki resim sınıfları gösteriyor.
:::

::: figure fig:canf-gl2-classes {fig=a4-canf-gl2-classes width=0.95}
$3$ elemanlı cisim üzerinde $2 \times 2$ matrislerin $12$ benzerlik sınıfı, her tip için bir satır. Her kutu bir sınıftır; içinde değişmez çarpanları yazılıdır ve genişliği sınıftaki matris sayısıdır. $0$ özdeğerli tekil matrislerin sınıfları boyalıdır. Diğerleri $\mathrm{GL}_2$'nin $8$ eşlenik sınıfıdır.
:::

Aynı yöntem daha büyük matrislerin sınıflarını da sayar. Ayrıca $\mathrm{GL}_n(F)$ grubunun eşlenik sınıflarını verir. Bunlar, A8'de bu grupların karakterleri için başlangıç noktasıdır.

::: check chk:canf-finite-fields
1. $5$ elemanlı cisim üzerinde $2 \times 2$ matrislerin kaç benzerlik sınıfı vardır? Aynı cisim üzerinde $\mathrm{GL}_2$'nin kaç eşlenik sınıfı vardır?
2. $2$ elemanlı cisim üzerinde $2 \times 2$ matrislerin hangi sınıfları, $A^2 = I$ olan bir $A$ matrisi içerir?
3. $3$ elemanlı cisim üzerinde $\mathrm{GL}_2$ için büyüklükleri kontrol edin: toplam $48$ eder mi?
:::
