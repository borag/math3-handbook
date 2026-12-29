---
title: Eski ispat neden işe yaramaz
source: content/F13-proof-theory/04-gentzen/01-gent-opening.md
source_hash: "293931a7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 1, denklemler için küçük bir kural topluluğuyla başlamış ve $0 = 1$'in bunlardan bir türetimi olmadığını ispatlamıştı (@prop:hilp-toy-consistent). İspat kısaydı. Bir türetimin her satırının, bir makinenin kontrol edebileceği bir özelliği vardır ve $0 = 1$'de bu özellik yoktur. Aynısını Peano aritmetiği için deneyelim.

## Birinci plan: doğruluk

$\mathsf{PA}$ içindeki bir ispatın bir satırı, niceleyicili bir formüldür. Bütün satırların ortak özelliği doğal sayılarda doğruluktur. $\forall x \, A(x)$'in doğru olduğunu kontrol etmek için $A(0), A(1), A(2), \dots$ formüllerini kontrol etmek gerekir ve bunu hiçbir makine bitiremez. Niceleyiciler arttıkça iş daha da zorlaşır.

Özelliğin karar verilebilir olması gerekmez. Onu $\mathsf{PA}$ içinde tanımlamayı ve aksiyomların bu özelliği taşıdığını, kuralların da onu koruduğunu $\mathsf{PA}$ içinde ispatlamayı deneyebiliriz. Tarski teoremi bunun daha ilk adımda başarısız olduğunu söyler: Aritmetiğin hiçbir formülü, aritmetik cümlelerinin doğruluğunu tanımlamaz (@thm:inc-tarski). Kümeler teorisi bunu tanımlayabilir, bu yüzden kümeler teorisi $\mathsf{PA}$'nın tutarlı olduğunu ispatlar. Ama bu, ispatın konusu olan teoriden daha güçlü araçlarla yapılan bir ispattır.

## İkinci plan: kesmeleri kaldırmak

Bölüm 2'de başka bir tutarlılık ispatı vardır. Kesme elemesinden sonra bir türetimdeki her formül, son sekuentteki bir formülün alt formülüdür (@cor:focl-subformula). Demek ki boş sekuent türetilebilir değildir. Burada doğruluğa ihtiyaç yoktur.

$\mathsf{PA}$ için aksiyomlara ne olacağını söylemeliyiz. Aksiyomlar bir değilleme işaretiyle son sekuentte kalırsa, $\neg B_1, \dots, \neg B_k, \; 0 = 1$'in kesmesiz bir türetimi hiçbir şey göstermez: $\neg B_i$ formüllerinin alt formülleri herhangi formüller olabilir. Bu yüzden tümevarım aksiyomlarını sekuentten çıkarıp onlardan bir kural yaparız. Başlangıçtan ve adımdan, herhangi bir $t$ terimi için sonucu çıkarın:
$$ \text{şunlardan:} \quad \Gamma, A(0) \quad \text{ve} \quad \Gamma, \neg A(y), A(S(y)) \quad \text{şunu çıkarın:} \quad \Gamma, A(t) . $$ {#eq:gent-induction-rule}
Burada $y$ değişkeni $\Gamma$ içinde serbest değildir ve $A(x)$ içinde geçmez. Bu, *tümevarım kuralıdır*. Kesmelerle birlikte aksiyomlar kadar güçlüdür (@exr:gent-induction-rule).

Şimdi kesmeleri kaldırmak istiyoruz. $\forall x \; S(0 + x) = S(x)$'in bir türetimine bakın. Bu türetim önce tümevarımla $0 + z = z$'yi ispatlar, sonra bunu bir adım için kullanır. $D$, @def:pa-robinson içindeki toplama aksiyomları olan Q4 ve Q5'in değillemelerinin kümesi olsun.

| Satır | Sekuent | Kural |
| --- | --- | --- |
| 1 | $D, \ 0 + 0 = 0$ | vardır, bir aksiyomdan |
| 2 | $D, \ 0 + y \ne y, \ 0 + S(y) = S(y)$ | vardır (iki kez), bir aksiyomdan |
| 3 | $D, \ 0 + z = z$ | tümevarım, satır 1 ve 2'den |
| 4 | $0 + z \ne z, \ S(0 + z) = S(z)$ | aksiyom |
| 5 | $D, \ S(0 + z) = S(z)$ | $0 + z = z$ üzerinde kesme, satır 3 ve 4'ten |
| 6 | $D, \ \forall x \; S(0 + x) = S(x)$ | her, $z$ özdeğişkeniyle |

@lem:focl-reduction ispatı kesmeyi yukarı taşırdı. Sağda bir aksiyom vardır, dolayısıyla onun üstünde bir şey yoktur. Solda ise son kuralın öncüllerinde $0 + z = z$ formülüne ihtiyaç duyardı. Ama bu öncüller $0$'dan ve $y$'den söz eder (@fig:gent-opening). Formülü bir literal olduğu hâlde kesme takılıp kalır.

Bu örnekte kesmesiz başka bir türetim vardır: Tümevarımı doğrudan $S(0 + x) = S(x)$ formülü için kullanın. Bu onarım şanstır. Bir tümevarım sık sık iddiadan fazlasını söyleyen bir formül gerektirir ve o zaman iddiayı bu formülden çıkaran kesmeden bu yolla kaçınılamaz.

## z bir sayı olsaydı?

Satır 3-5'te $z$'nin yerine 3 sayısını koyun. O zaman tümevarıma hiç gerek kalmaz. $0 + x = x$ için $A(x)$ yazın. Satır 2 her $y$ için doğrudur, bu yüzden şunların türetimleri elimizdedir:
$$ A(0), \qquad \neg A(0), A(1), \qquad \neg A(1), A(2), \qquad \neg A(2), A(3), $$
Hepsinin yanında $D$ de bulunur. Üç kesme $A(3)$'ü verir ve bu kesmeler olağan kesmelerdir. Yukarı taşınabilirler. Demek ki tümevarım yalnızca $z$ değişkeni yüzünden takılmıştır. Değişken daha sonra, satır 6'daki $\forall$ kuralıyla ortadan kalkar.

Bölümün fikri budur. “Herhangi bir sayı” için bir değişken kullanmayız. Satır 6'nın yerine, her sayı için bir tane olmak üzere sonsuz sayıda öncül alırız:
$$ \text{şunlardan:} \quad \Gamma, A(0), \quad \Gamma, A(1), \quad \Gamma, A(2), \quad \dots \quad \text{şunu çıkarın:} \quad \Gamma, \forall x \, A(x) . $$
O zaman türetimde niceleyicilerin dışında değişken yoktur ve her tümevarım kesmelere açılır.

Bunun bedeli, bir türetimin sonsuz bir ağaç olmasıdır. Yüksekliği de sonsuz olabilir. $A(3)$ için 3 kesme gerekti, $A(n)$ için $n$ tane gerekir; bu yüzden hiçbir sonlu sayı bütün öncüllerin yüksekliklerini sınırlamaz. Kesme elemesinin ispatı yükseklikler üzerinde bir tümevarımdır ve şimdi ordinaller üzerinde bir tümevarımdır. Üç soruyu cevaplamalıyız:

- Yükseklik olarak hangi ordinaller ortaya çıkar? Cevap Kısım 4.4 ve 4.5'tedir: Hepsi $\varepsilon_0$'ın altındadır.
- Bu büyük ordinal gerekli midir, yoksa sınırımız mı kötüdür? Kısım 4.6 ve 4.7 daha küçük hiçbir ordinalin yetmediğini gösterir.
- Nesneler sonsuzsa ne kazanılmıştır? Kısım 4.8 sonlu nesnelere döner ve o zaman $\mathsf{PA}$'da bulunmayan tek şey, kodlar hakkında tek bir ilkedir.

::: check chk:gent-opening

1. Satır 3-5'te $z$'nin yerine 2 sayısını koyun. Tümevarımın yerini hangi kesmeler, hangi formüller üzerinde alır?
2. Tümevarım kuralı herhangi bir $t$ terimine izin verir. Hangi terimler için kural yukarıdaki gibi kesmelere açılabilir?
3. Kümeler teorisi $\mathsf{PA}$'nın tutarlı olduğunu birinci planla ispatlar. Bu, Tarski teoremiyle çelişir mi?
:::
