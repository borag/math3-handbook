---
title: Savitch teoremi
source: content/D14-computational-complexity/03-space-complexity/04-spcx-savitch.md
source_hash: "785754d5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Zaman için, tahminlerin yerine deterministik bir makine koymanın bilinen en iyi yolu üstel bir çarpana mal olur. Alan için labirent yöntemi çok daha fazlasını verir.

::: theorem thm:spcx-savitch (Savitch) {lean="none: Mathlib has no space classes"}
$S$ alanda kurulabilir olsun ve $S(n) \geq \log n$ olsun. O zaman şu geçerlidir:
$$ \mathrm{NSPACE}(S) \subseteq \mathrm{SPACE}(S^2) . $$
Buna [[savitch-theorem|**Savitch teoremi**]] (Savitch's theorem) denir.
:::

İspat, labirent yöntemini konfigürasyon çizgesi üzerinde çalıştırır. Bu çizge bellek için fazla büyüktür, ama ayrıtları hesaplanabilir.

::: algorithm alg:spcx-savitch (Yarıya bölerek yollar)
Reach($C$, $D$, $i$), köşeleri $m$ uzunluğundaki kelimeler olan bir çizgede $C$'den $D$'ye en çok $2^i$ ayrıtlı bir yol olup olmadığını söyler.

1. eğer $i = 0$ ise: $C = D$ ise ya da $C$'den $D$'ye bir ayrıt varsa evet döndürün, aksi hâlde hayır döndürün
2. $m$ uzunluğundaki her $E$ kelimesi için:
3. $\quad$ eğer Reach($C$, $E$, $i - 1$) ve Reach($E$, $D$, $i - 1$) ise: evet döndürün
4. hayır döndürün
:::

::: proof
$N$, $A$'ya $c \, S(n)$ alanında karar versin. @thm:spcx-space-time teoreminin ispatındaki gibi, $N$'nin bir konfigürasyonunu hep aynı $m = O(S(n))$ uzunluğunda bir kelime olarak yazarız; burada $m$ en az $1$'dir. $G_x$ çizgesinin köşeleri $m$ uzunluğundaki $2^m$ kelimedir, ayrıtları ise $N$'nin $x$ üzerindeki adımlarıdır. Konfigürasyon olmayan kelimelerin ayrıtı yoktur. @thm:spcx-path-nl-complete teoreminin ispatındaki gibi, $N$'nin tek bir kabul konfigürasyonu $C_{\mathrm{acc}}$ vardır.

*Algoritma doğrudur.* En çok $2^i$ ayrıtlı bir yolun, $i \geq 1$ iken, onu her biri en çok $2^{i-1}$ ayrıtlı iki parçaya ayıran bir $E$ köşesi vardır. Tersine, böyle iki parça en çok $2^i$ ayrıtlı bir yol oluşturur. $i$ üzerinde tümevarımla, Reach doğru cevabı verir. $N$, $x$'i kabul ediyorsa, başlangıç konfigürasyonu $C_0$'dan $C_{\mathrm{acc}}$'ye tekrarlanan köşesi olmayan bir yol vardır. Bu yolun ayrıt sayısı $2^m$'den azdır. Demek ki $N$, $x$'i ancak ve ancak Reach($C_0$, $C_{\mathrm{acc}}$, $m$) evet diyorsa kabul eder.

*Şeritler.* Deterministik bir makine önce $m$ hücre işaretler. Sonra bir şerit üzerinde bir yığın tutar. O anda açık olan her soru için yığında bir kayıt vardır: $C$, $D$ ve $E$ kelimeleri ile birinci yarının mı yoksa ikinci yarının mı sorulduğunu söyleyen bir işaret. $i$ düzeyi, kayıtların sayısından çıkar. Yeni bir soru sormak için makine bir kayıt ekler. Cevap gelince kaydı siler ve alttaki kayıtta bulunan işaretle ya da sonraki $E$ kelimesiyle devam eder.

*Sayım.* $m, \dots, 1$ düzeyleri için ortası $E$ olan en çok $m$ kayıt, $0$ düzeyi için de kısa bir kayıt vardır. $0$ düzeyi için makine $C$ ile $D$'yi karşılaştırır, $N$'nin tablosuna ve $x$'in bir harfine bakar. Bir kayıtta en çok $3m + 1$ harf vardır, bu yüzden alan $O(m^2) = O(S(n)^2)$ olur. Makine durur, çünkü her döngünün $2^m$ turu vardır ve derinlik en çok $m$'dir.
:::

::: example ex:spcx-savitch-path (Sekiz köşeli bir yol)
Çizge $1 \to 2 \to \dots \to 8$ yolu olsun ve Reach($1$, $8$, $3$) sorusunu soralım. Orta köşe $E$, sırayla $1, 2, \dots, 8$ değerlerini alır. Her iki yarıda da en çok $4$ ayrıt olabilir, bu yüzden işe yarayan ilk orta $E = 4$'tür. $E = 1$, $2$ ve $3$ için ikinci yarı başarısız olur. Altta, Reach($1$, $4$, $2$) ortayı $2$ olarak, Reach($4$, $8$, $2$) ise ortayı $6$ olarak bulur. @fig:spcx-savitch ortaların ağacını gösterir.

Açık olan üç sorunun her biri $3$ bitlik üç sayı tutar, bu yüzden herhangi bir anda en çok $3 \cdot 3 \cdot 3 = 27$ bit vardır. `examples/D14/space` içindeki `Reach` fonksiyonu toplam $443$ çağrı sayar.
:::

::: figure fig:spcx-savitch {fig=d14-spcx-savitch width=0.95}
Sekiz köşeli bir yol üzerinde Reach($1$, $8$, $3$) sorusu ve işe yarayan ortalar. Koyu kutular, makine $5$'ten $6$'ya giden ayrıta bakarken, yani bir anda, bellekte bulunan sorulardır. Açık renkli kutular silinmiştir ya da henüz yazılmamıştır.
:::

## Sonuçlar

::: corollary cor:spcx-npspace (Polinom alanda tahminler) {lean="none: Mathlib has no space classes"}
$\mathrm{NPSPACE} = \mathrm{PSPACE}$. Ayrıca $\mathrm{NL} \subseteq \mathrm{SPACE}(\log^2 n)$ ve $\mathrm{NL} \subsetneq \mathrm{PSPACE}$ olur.
:::

::: proof
$n^k$'nin karesi $n^{2k}$'dir. Bu, birinci önermeyi verir. İkincisi $S(n) = \ell(n)$ durumudur. $\log^2 n = o(n)$ olduğundan, @thm:spcx-hierarchy gereğince $\mathrm{SPACE}(\log^2 n) \subsetneq \mathrm{SPACE}(n) \subseteq \mathrm{PSPACE}$ olur.
:::

@fig:spcx-classes, @eq:spcx-chain zincirindeki sınıflar hakkında bildiklerimizi gösterir.

::: figure fig:spcx-classes {fig=d14-spcx-classes width=0.95}
$\mathrm{L}$'den $\mathrm{EXP}$'ye kadar sınıflar. Her biri solundakileri içerir. İki yay, farklı oldukları bilinen sınıfları birleştirir, bu yüzden bunları çevreleyen bütün çiftler de farklıdır. Diğer her çift için soru 24 Aralık 2026'da açıktı.
:::

$\mathrm{PATH}$ için Savitch'in makinesi $n^{O(\log n)}$ adıma ihtiyaç duyar. Genişlik öncelikli arama polinom zamana, ama yaklaşık $n$ bit belleğe ihtiyaç duyar. 24 Aralık 2026'da, $\mathrm{PATH}$ problemini aynı anda hem polinom zamanda hem de $O(\log^2 n)$ alanında çözen hiçbir yöntem bilinmiyordu.

::: check chk:spcx-savitch
1. Nondeterministik bir makine $5 n$ hücre kullanıyor. @thm:spcx-savitch deterministik bir makine hakkında ne söyler?
2. Reach birçok soru sorduğu hâlde, bir kayıttaki işaret için neden yalnızca bir bit yeter?
3. Yolu her düzeyde iki parçaya değil, dört parçaya ayırın. Alan nasıl değişir?
:::
