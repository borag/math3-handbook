---
title: Az şey bilen yollar
source: content/F13-proof-theory/10-second-order-arithmetic/06-soar-low-basis.md
source_hash: "02719237"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kleene ağacının hesaplanabilir bir yolu yoktur. O zaman bir yol ne kadar bilmek zorundadır? König lemmasının ispatı, hangi düğümlerin yukarısında sonsuz sayıda düğüm olduğunu sorabilirsek bir yol bulur. $\emptyset'$ durma problemi kâhin olunca bunu yapabiliriz. Biz daha az bilen bir yol arıyoruz.

## Düşük kümeler

Her $X$ kümesi için $\emptyset' \le_T X'$'tür, çünkü $\emptyset \le_T X$'tir ve Turing sıçraması monotondur (@prop:ahier-jump-monotone). Demek ki $\emptyset'$, bir Turing sıçramasının alabileceği en küçük değerdir.

::: definition def:soar-low (Düşük kümeler) {lean="none: the jump of a set as an oracle has no name in Mathlib"}
$X' \le_T \emptyset'$ olan bir $X$ doğal sayı kümesine **düşük küme** (low set) denir. $X$'in düşük olduğunu da söyleriz.
:::

F5'te bu sözcük @exr:ahier-low içindedir. Her hesaplanabilir küme düşüktür. Düşük bir küme hesaplanabilir olmayabilir, ama “$X$ hakkında soru sorabilen bu program durur mu?” biçimindeki sorular, $X$ olmadan sorulan aynı sorulardan daha zor değildir. Bizim için bir olgu önemlidir.

$\emptyset' \le_T X$ ise $X$ düşük değildir. Çünkü o zaman $\emptyset'' \le_T X'$'tür. $X$ düşük olsaydı $\emptyset'' \le_T \emptyset'$ çıkardı ve bu, @thm:ahier-jump ile çelişir.

## Turing sıçramasına yolda karar vermek

C. Jockusch ve R. Soare'nin 1972'de ispatladığı şu teoreme **düşük kümeler taban teoremi** (low basis theorem) denir: Hesaplanabilir ve sonsuz her 0-1 ağacının düşük bir yolu vardır [@jockuschsoare1972]. Bize tekrar tekrar kullanılabilen bir biçim gerekir, bu yüzden hesaplanabilir bir küme yerine düşük bir $X$ kümesinden başlıyoruz.

::: theorem thm:soar-low-basis (Düşük kümeler taban teoremi) {lean="none: the jump of a set as an oracle has no name in Mathlib"}
$X$ düşük olsun, $T$ de $T \le_T X$ olan sonsuz bir 0-1 ağacı olsun. O zaman $T$'nin, $X \oplus P$ düşük olacak biçimde bir $P$ yolu vardır.
:::

Demek ki $P$ de düşüktür, çünkü $P \le_T X \oplus P$'dir. Hesaplanabilir ağaçlar için olan önerme $X = \emptyset$ durumudur. “Taban” eski bir sözcüktür: Bu türden her ağacın, düşük kümeler ailesinde bir yolu vardır.

Fikir, Turing sıçramasına, yolu bilmeden *önce* karar vermektir. $X$ hakkında ve yol hakkında soru soran bir $e$ programını alın. $e$ girdisinde duracak mıdır? Bu, yola bağlıdır. Bu yüzden yalnızca, üzerinde programın durmadığı düğümleri tutmaya çalışırız. Ya sonsuz sayıda düğüm kalır ve bunlarla devam ederiz. Ya da yalnızca sonlu sayıda düğüm kalır ve o zaman program her yolda durur. İki durumda da $e$ için olan soru, daha seçebileceğimiz bütün yollar için cevaplanmıştır.

::: example ex:soar-three-questions (Bir program için üç soru)
@ex:soar-level-five içindeki $T$ ağacını alın ve 7 numaralı programdan sonraki hiçbir programın durmadığını varsayın. $e$, bir yolun 3, 4, 5, ... numaralı basamaklarını, her adımda bir basamak olmak üzere okuyan ve 1 bulur bulmaz duran program olsun. Üç soru vardır.

1. *Tek bir $\sigma$ düğümü için: Cevapları $\sigma$ verirse $e$, en çok $|\sigma|$ adımda durur mu?* Sonlu bir test buna karar verir. 00101 düğümünde 2 adımdan sonra durur, çünkü 4 numaralı basamak 1'dir. 00100'da durmaz: 5 numaralı basamağı sorar ve düğüm bunun için fazla kısadır.
2. *$e$'nin durmadığı bütün düğümlerin ağacı hâlâ sonsuz mudur?* Böyle düğümlerde 3. yerden sonra yalnızca sıfırlar vardır. Bu ağacın 0'dan 7'ye kadar olan düzeylerinde 1, 2, 4, 2, 2, 2, 2 ve 0 düğüm vardır. Sonludur, çünkü program 3, 3 numaralı basamağı 1 olmaya zorlar.
3. *$e$, sonunda seçeceğimiz $P$ yolunda durur mu?* Hangi yolu seçersek seçelim, evet. Ağacın tamamını tutarız ve cevap elimizdedir.

Şimdi $e$, 4 numaralı basamaktan başlasın. O zaman daha küçük ağacın 0'dan 10'a kadar olan düzeylerinde 1, 2, 4, 2, 4, 4, 4, 2, 2, 2 ve 2 düğüm vardır ve sayı 2 olarak devam eder. Sonsuzdur. Bu daha küçük ağaçla devam ederiz. Onun yollarının hiçbirinde program durmaz ve bu, 3. soruyu yeniden cevaplar.
:::

Önemli olan 2. sorudur. “Ağaç sonludur”, bir $\Sigma^0_1$ önermesidir: Bir düzey boştur. Demek ki onu $X'$ kâhini cevaplar. @fig:soar-low-basis iki cevabı da gösterir.

::: figure fig:soar-low-basis {fig=f13-soar-low-basis width=0.95}
İspatın iki adımı. Birinci program için, üzerinde durmadığı düğümler (koyu) sonlu bir düzeyde biter. Ağacın tamamını tutarız. İkinci program için bunlar sonsuza kadar sürer ve yalnızca onlarla devam ederiz. 7. düzeyin üstünde açık renkli düğümler çizilmemiştir.
:::

::: proof {of=thm:soar-low-basis}
Teorilerin dışında, $\mathbb{N}$ hakkında, dört adımda akıl yürütüyoruz. Sıfır ve birlerden oluşan bir $\sigma$ dizgisi için $X \oplus \sigma$, $2i$ hakkındaki soruları $X$ ile, $2i + 1$ hakkındaki soruları $\sigma(i)$ basamağıyla cevaplayan kâhin olsun. Bir çalışma $\sigma$'nın sonundan öteki bir basamağı sorarsa durmadığını söyleriz.

*Adım 1: ağaçlar.* Her $e$ kâhinli programı için şu tanımı yapalım:
$$ U_e = \{ \sigma : \text{program } e \text{, şu kâhinle } X \oplus \sigma \text{ ve şu girdide } e \text{ en çok } |\sigma| \text{ adımda durmaz} \} . $$
$\sigma \in U_e$ ise her $\rho$ başlangıç dilimi $U_e$'dedir. Çünkü $\rho$'nun cevaplarıyla en çok $|\rho|$ adımda duran bir çalışma, $\sigma$'nın cevaplarıyla da aynısını yapar. Şimdi $T_0 = T$ ve
$$ T_{e + 1} = \begin{cases} T_e \cap U_e & \text{bu küme sonsuzsa,} \\ T_e & \text{değilse} \end{cases} $$ {#eq:soar-thinner-trees}
olsun. Tümevarımla, bütün $T_e$'ler sonsuz ağaçlardır ve $T_0 \supseteq T_1 \supseteq T_2 \supseteq \dots$'dir.

*Adım 2: yol.* $T_\infty$, her $T_e$'de bulunan bütün düğümlerin kümesi olsun. Bir ağaçtır. Her $n$ düzeyinde bir düğümü vardır: Her $T_e$'de, $n$ uzunluğundaki en çok $2^n$ dizgiden en az biri vardır ve bu dizgilerin kümeleri $e$ ile birlikte yalnızca küçülür. Demek ki bir $e$'den sonra değişmezler ve kalan boş değildir. König lemması (@thm:psc-konig) gereğince $T_\infty$'un bir $P$ yolu vardır. Bu, her $T_e$'nin, dolayısıyla $T$'nin bir yoludur.

*Adım 3: $X \oplus P$'nin Turing sıçraması.* Şunu iddia ediyoruz:
$$ e \in (X \oplus P)' \iff T_e \cap U_e \text{ sonludur} . $$ {#eq:soar-forced-jump}
$T_e \cap U_e$'nin sonsuz olduğunu varsayalım. O zaman $T_{e + 1} \subseteq U_e$'dir, dolayısıyla $P$'nin bütün başlangıç dilimleri $U_e$'dedir. $e$ programı $X \oplus P$ kâhiniyle $e$ girdisinde dursaydı, bunu $t$ adımdan sonra yapardı ve sonlu sayıda soru sorardı (@prop:ahier-use). $P$'nin yeterince uzun olan ve uzunluğu en az $t$ olan bir başlangıç dilimi $U_e$'de olmazdı. Demek ki $e \notin (X \oplus P)'$'dür. Şimdi $T_e \cap U_e$'nin sonlu olduğunu varsayalım. $P$'nin bütün başlangıç dilimleri $T_e$'dedir. Demek ki onlardan biri, $\sigma$, $U_e$'de değildir. O zaman $e$ programı $X \oplus \sigma$ kâhiniyle $e$ girdisinde durur ve $X \oplus P$ ile de aynısını yapar.

*Adım 4: $\emptyset'$ kâhini yeter.* $\emptyset'$ kâhiniyle, $e = 0, 1, 2, \dots$ için birer birer, $T_e \cap U_e$'nin sonlu olup olmadığını hesaplarız. Yanımızda, $T_e$'ye $X$ kâhiniyle karar veren bir program taşırız. Bu programdan ve $e$'den, hiçbir kâhin gerektirmeyen bir kuralla iki program daha yazabiliriz. Biri $T_e \cap U_e$'ye $X$ kâhiniyle karar verir. Öbürü onu kullanarak $T_e \cap U_e$'nin boş bir düzeyini arar ve bulursa durur. İkincisinin durup durmadığını sormak, $X'$ kâhinine bir sorudur (@thm:ahier-jump) ve $X$ düşük olduğundan $X' \le_T \emptyset'$'tür. Cevap, $T_{e + 1}$'e hangi programın karar verdiğini, $T_e$ için olanın mı yoksa $T_e \cap U_e$ için olanın mı, söyler ve devam ederiz.

@eq:soar-forced-jump gereğince bu cevaplar $(X \oplus P)'$ kümesine karar verir. Demek ki $(X \oplus P)' \le_T \emptyset'$'tür ve $X \oplus P$ düşüktür.
:::

Bu teorem gereğince Kleene ağacının düşük bir yolu vardır ve yol hesaplanabilir değildir. Demek ki hiçbir programın karar veremediği düşük kümeler vardır.

## WKL₀, ACA₀'dan daha zayıftır

Şimdi teoremi tekrar tekrar kullanıyoruz. Her adımda bir ağacın bir yolunu ekliyoruz.

::: corollary cor:soar-wkl-not-aca (Zayıf König lemması Turing sıçramasını vermez) {lean="none: the proof rests on the low basis theorem, which this library has not stated yet"}
$\mathsf{WKL}_0$'ın, bütün kümeleri düşük olan bir ω-modeli vardır. Bu model $\emptyset'$ kümesini içermez. Demek ki $\mathsf{WKL}_0$, $\mathsf{ACA}_0$'ı ispatlamaz.
:::

::: proof
Akıl yürütme ω-modelleri hakkındadır.

*Zincir.* $X_0 \le_T X_1 \le_T X_2 \le_T \dots$ düşük kümelerini kuruyoruz. $X_0 = \emptyset$ olsun. $s$ adımında $s$, $(i, e)$ ikilisinin kodu olsun. Bir ikilinin kodu en az iki elemanı kadar büyüktür, dolayısıyla $i \le s$'dir ve $X_i$ zaten vardır. $e$ kâhinli programı $X_i$ kâhiniyle sonsuz bir $T$ 0-1 ağacına karar veriyorsa $T \le_T X_i \le_T X_s$'dir. @thm:soar-low-basis gereğince $T$'nin, $X_{s + 1} = X_s \oplus P$ düşük olacak biçimde bir $P$ yolu vardır. Bütün öbür durumlarda $X_{s + 1} = X_s$ olsun.

*Model.* $\mathcal{S}$, bir $s$ için $Y \le_T X_s$ olan bütün $Y$'lerin ailesi olsun. Bir Turing idealidir. Birinci özellik $\le_T$ geçişli olduğu için sağlanır. $s \le r$ olmak üzere $Y \le_T X_s$ ve $Z \le_T X_r$ ise $Y \oplus Z \le_T X_r$'dir. Demek ki $\mathcal{S}$, @thm:soar-turing-ideals gereğince $\mathsf{RCA}_0$'ın bir modelidir. $T \in \mathcal{S}$ sonsuz bir 0-1 ağacı olsun. Bir $e$ programı ona bir $X_i$ kâhiniyle karar verir. $(i, e)$'nin $s$ kodunu alın. $s$ adımında $T$'nin bir yolunu ekledik, dolayısıyla $\mathcal{S}$ bir yol içerir. Demek ki zayıf König lemması $\mathcal{S}$'de doğrudur.

*Turing sıçraması yoktur.* Her $Y \in \mathcal{S}$ düşüktür, çünkü $Y' \le_T X_s' \le_T \emptyset'$'tür. $\emptyset'$ kümesinin düşük olmadığını gördük. Demek ki $\emptyset' \notin \mathcal{S}$'dir. Ama $\mathsf{ACA}_0$'ın her ω-modeli $\emptyset'$ kümesini içerir (@sec:soar-aca). Demek ki $\mathcal{S}$, $\mathsf{WKL}_0$'ın bir modelidir, $\mathsf{ACA}_0$'ın değildir.
:::

Önceki kısımla birlikte iki boşluğumuz vardır. $\mathrm{REC}$ ailesi $\mathsf{RCA}_0$'ın bir modelidir, $\mathsf{WKL}_0$'ın değildir. $\mathcal{S}$ ailesi $\mathsf{WKL}_0$'ın bir modelidir, $\mathsf{ACA}_0$'ın değildir. Özellikle, sınırlı ve artan diziler hakkındaki teorem, $\mathsf{RCA}_0$ üzerinde Heine-Borel teoreminden ispatlanamaz.

::: check chk:soar-low-basis

1. @ex:soar-three-questions içinde program 3. yerden başlayarak bir 0 basamağı arasın. Daha küçük ağaç sonlu mudur?
2. @thm:soar-low-basis teoreminin ispatı $X$'in düşük olduğunu nerede kullanır?
3. Sonuç için, *hesaplanabilir* ve sonsuz her 0-1 ağacının düşük bir yolu olduğunu bilmek neden yetmez?
:::
