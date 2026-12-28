---
title: Hesaplama
source: content/C7-combinatorial-optimization/07-total-unimodularity/09-tuni-computing.md
source_hash: "9bda48a1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@eq:tuni-knapsack sırt çantasını, Kısım 7.7'deki $x_1 + x_2 + x_5 \le 2$ eşitsizliğiyle elle çözün. Yeni gevşetmenin değeri $78.5$'tir, ama çözümü hâlâ tam sayılı değildir. İki örtü daha ekliyoruz: $\{2, 3, 5\}$ ve $\{1, 2, 3\}$. Şimdi değer, $(\frac12, 1, \frac12, \frac16, \frac12)$'de $\frac{235}{3} = 78.33$'tür ve artık hiçbir örtü eşitsizliği ihlal edilmez. Şimdi ne olacak? *Dallanırız*: ya $x_1 = 1$ ya da $x_1 = 0$'dır. İki yeni program bu noktayı içermez ve her tam sayılı çözüm bunların birindedir.

## Dal ve kesme

C4, tam sayılı programları dal ve sınır yöntemiyle çözer (@alg:ncvx-branch-bound). Ağacın düğümlerinde geçerli eşitsizlikler de eklersek yönteme **dal ve kesme yöntemi** (branch and cut) denir. Onu, $c$ tam sayılı bir satır olmak üzere $Ax \le b$, $x \in \{0, 1\}^n$ kısıtlı $\max cx$ programı için betimliyoruz. Kesmeler, *bütün* çözümler için geçerli olan eşitsizliklerden oluşan sonlu bir $\mathcal{A}$ ailesinden gelir; ailenin, verilen bir noktanın ihlal ettiği bir eşitsizliği arayan bir yordamı vardır.

::: algorithm alg:tuni-branch-and-cut (Dal ve kesme yöntemi) {lean="none: checked by the Go tests"}
Girdi: program ve $\mathcal{A}$ için yordam. *En iyi çözüm* başlangıçta boştur, değeri $-\infty$'dur. Listede bir düğüm vardır: $0 \le x \le 1$ ile gevşetme.

1. Liste boşsa en iyi çözümü döndürün. Değilse listeden bir düğüm alın.
2. Onun doğrusal programını çözün. Çözümü yoksa 1. adıma gidin. Varsa $x$ bir optimal çözüm, $v$ de değeri olsun.
3. Yordamdan, $\mathcal{A}$'nın $x$ tarafından ihlal edilen bir eşitsizliğini isteyin. Bulursa onu düğüme ekleyin ve 2. adıma gidin.
4. $\lfloor v \rfloor$ en çok en iyi değer kadarsa 1. adıma gidin.
5. $x$ tam sayılıysa yeni en iyi çözüm odur. 1. adıma gidin.
6. $x_j$'si tam sayı olmayan bir $j$ seçin. Listeye düğümün, birinde $x_j = 0$ ve öbüründe $x_j = 1$ olan iki kopyasını koyun. 1. adıma gidin.
:::

::: proposition prop:tuni-branch-correct (Dal ve kesme yöntemi doğrudur) {lean="none: checked by the Go tests"}
Algoritma, birinci düğümden herhangi bir düğüme giden yolda en çok $\lvert \mathcal{A} \rvert$ kesmeyle, en çok $2^{n+1} - 1$ düğümden sonra durur. Bir optimal çözüm döndürür; programın çözümü yoksa hiçbir çözüm döndürmez.
:::

::: proof
Bir düğümdeki çözüm, ona ve üstündeki düğümlere eklenen bütün eşitsizlikleri sağlar. Demek ki böyle bir yolda hiçbir eşitsizlik iki kez gelmez. Sabitlenen bir bilinmeyen tam sayıdır, dolayısıyla aşağıda bir daha seçilmez. Demek ki ağacın derinliği en çok $n$'dir ve en çok $2^{n+1} - 1$ düğümü vardır.

Algoritma bir çözüm döndürürse bu çözüm tam sayılıdır ve $Ax \le b$'yi sağlar. $x^*$ bir optimal çözüm olsun. Birinci düğüm onu içerir. Bir kesme onu atmaz ve $x^*$'ı içeren bir düğüm dallanırsa iki yeni düğümden biri onu içerir. Demek ki $x^*$'ı içeren ve dallanmayan bir düğüm vardır. Orada doğrusal programın $v \ge cx^*$ olan bir çözümü vardır ve sonda en iyi değer, 4. ya da 5. adım gereğince en az $\lfloor v \rfloor \ge cx^*$'dır.
:::

$Ax \le b$'nin çok fazla satırı varsa bunların bazılarıyla başlayıp öbürlerini $\mathcal{A}$'ya koyabiliriz. Yordam, çözüm olmayan her tam sayılı $x$ için ihlal edilen bir satır bulursa ispat doğru kalır. Bölüm 12 bunu turlar için yapar.

@fig:tuni-tree iki çalıştırma gösterir. Her adım bir doğrusal program ve bir aramadır; dual simpleks yöntemi son tablodan devam eder. Düğüm sayısı $n$'ye göre üstel olabilir. P, NP'ye eşit değilse kesmeler ve bilinmeyenler için hiçbir polinom zamanlı kural, düğüm ve kesme sayılarını bütün programlar için polinom tutmaz (@prop:tuni-binary-np-complete).

::: figure fig:tuni-tree {fig=c7-tuni-tree width=0.98}
Sırt çantası için iki çalıştırma. Sol: kesmesiz yedi düğüm vardır. Sağ: birinci düğümdeki üç örtü eşitsizliğiyle beş düğüm vardır. Bir düğümdeki sayı, onun son doğrusal programının değeridir. Boyalı düğümlerin tam sayılı bir çözümü vardır; kesikli düğümler o ana kadarki en iyi çözümü geçemez. Kalın kenarlı düğümlerin değeri optimal değer olan 78'dir.
:::

Yükseltilmiş örtülerle ilk kesme $x_1 + x_2 + x_3 + x_5 \le 2$'dir. O zaman birinci doğrusal programın $\{2, 4, 5\}$ tam sayılı çözümü vardır ve yalnızca bir düğüm olur.

## Kesmelerin kazandırdığı

Programımız $\frac12$'ye en yakın bilinmeyeni seçer ve $x_j = 1$ olan düğümü önce alır. Onu rastgele programlar üzerinde çalıştırdık. Bir satırın elemanları 10'dan 50'ye kadar rastgeledir, sağ taraf toplamlarının yarısıdır ve değerler ağırlıklara yakındır. Bu, seçimi zorlaştırır. Her sayı beş programın toplamıdır.

| $n$ | satırlar | düğümler: kesmesiz | örtüler | yükseltilmiş | pivotlar: kesmesiz | örtüler | yükseltilmiş |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 6 | 1 | 183 | 37 | 17 | 451 | 137 | 88 |
| 8 | 1 | 455 | 109 | 73 | 1456 | 492 | 327 |
| 10 | 1 | 475 | 163 | 61 | 1742 | 741 | 352 |
| 12 | 1 | 1097 | 381 | 185 | 4669 | 2131 | 955 |
| 8 | 3 | 441 | 135 | 83 | 1373 | 761 | 449 |

Daha çok satırı olan bir programda bir pivot daha pahalıdır, arama da zaman alır. Yine de burada yükseltilmiş örtüler işin çoğunu kazandırır. Eksiksiz bir arama, bütün bu programlar için ve ayrıca hem pozitif hem negatif elemanları olan, 45'inin çözümü olmayan 150 rastgele program için değerleri karşılaştırır.

Bir çözücü, bir sayının ne zaman tam sayı olduğuna da karar vermelidir. Programımız kesin kesirler kullanır, dolayısıyla sorunun bir cevabı vardır. Ama kesirler uzar. Büyük çözücüler yuvarlanmış sayılarla hesaplar ve küçük bir tolerans içindeyse $x_j$'yi tam sayı kabul eder. O zaman bir kesme bir hata yüzünden bir çözümü atabilir ya da cevap bir satırı biraz ihlal edebilir. Bu yüzden cevabı yuvarlayın ve onu özgün satırlarda kesin sayılarla kontrol edin.

::: pitfall pit:tuni-local-cuts (Yalnızca bir düğümün altında geçerli olan kesmeler)
@alg:tuni-branch-and-cut içinde her kesme bütün çözümler için geçerlidir, dolayısıyla onu her yerde kullanabiliriz. Bir düğümün tablosundan gelen bir Gomory kesmesi, dalların $x_j \le 0$ ya da $x_j \ge 1$ satırlarını kullanabilir. O zaman yalnızca bu düğümün altında geçerlidir ve ağacın başka bir kısmına geçtiğimizde silinmelidir.
:::

::: check chk:tuni-computing
1. Algoritmanın 4. adımı en iyi değerle neden $v$'yi değil de $\lfloor v \rfloor$'yi karşılaştırır?
2. Algoritma, $n = 1$ ve iki satır olarak yazılan $2x_1 = 1$ koşulu için ne yapar?
3. @fig:tuni-tree resminin sol ağacında değeri $75.75$ olan düğümün altında düğüm yoktur. Neden?
4. Algoritmanın 3. adımı, ihlal edilen bütün eşitsizlikler bulunmadan durabilir mi? @prop:tuni-branch-correct, ihlal edilen her eşitsizliği bulan bir arama gerektirir mi?
:::
