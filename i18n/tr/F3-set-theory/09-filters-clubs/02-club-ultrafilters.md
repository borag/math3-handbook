---
title: Ultrafiltreler
source: content/F3-set-theory/09-filters-clubs/02-club-ultrafilters.md
source_hash: "04e89b09"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir filtre, bazı kümelerin büyük olduğunu söyler. Her küme hakkında karar vermesi gerekmez. $\omega$ üzerindeki Fréchet filtresi ne çift sayıları ne de tek sayıları içerir. Bir ultrafiltre her küme hakkında karar verir.

::: definition def:club-ultrafilter (Ultrafiltre)
$S$ üzerinde bir **ultrafiltre** (ultrafilter), her $A \subseteq S$ için $A \in U$ ya da $S \setminus A \in U$ olan, $S$ üzerinde bir $U$ filtresidir.
:::

::: lean def:club-ultrafilter
:::

İkisi birden olmaz: $A \cap (S \setminus A) = \emptyset$ ve bir filtre $\emptyset$ kümesini içermez. Böylece bir ultrafiltre, $S$'nin alt kümelerini büyükler ve küçükler diye ayırır ve büyük bir kümenin tümleyeni küçüktür. Her $a \in S$ noktası için $\langle \{a\} \rangle$ esas filtresi bir ultrafiltredir. $a \in A$ ise $A$'yı, $a \notin A$ ise $S \setminus A$'yı içerir. Ona *$a$ noktasındaki esas ultrafiltre* diyoruz. @fig:club-ultrafilter-choice bir ultrafiltrenin yaptığı seçimi gösteriyor.

::: figure fig:club-ultrafilter-choice {fig=f3-club-ultrafilter-choice width=0.75}
Bir $A$ alt kümesine ve onun tümleyeni $S \setminus A$ kümesine kesilmiş bir $S$ kümesi. Bir $U$ ultrafiltresi iki parçadan tek birini içerir, burada renkli olan $A$'yı. $A$'yı yeniden keserseniz $U$, iki yeni parçadan tek birini içerir.
:::

F2, Bölüm 2 filtreleri ve ultrafiltreleri bir Boole cebirinde tanımlar (@def:bool-filter, @def:bool-ultrafilter). $S$'nin alt kümeleri bir Boole cebri oluşturur ve bu cebirde iki tanım bizim tanımımızla uyuşur. Sonraki önerme tanımın iki başka biçimini verir.

::: proposition prop:club-ultrafilter-char (Bir ultrafiltrenin üç biçimi)
$U$, $S$ üzerinde bir filtre olsun. Şu önermeler denktir.

1. $U$ bir ultrafiltredir.
2. $U$ maksimal bir filtredir: $S$ üzerinde hiçbir filtre $U$'yu öz alt küme olarak içermez.
3. Her $A, B \subseteq S$ için $A \cup B \in U$ ise $A \in U$ ya da $B \in U$.
:::

::: proof
*1'den 3 çıkar.* $A \cup B \in U$ ve $A \notin U$ olsun. O zaman $S \setminus A \in U$, dolayısıyla $(A \cup B) \cap (S \setminus A) \in U$. Bu küme $B$'nin bir alt kümesidir, bu yüzden $B \in U$.

*3'ten 1 çıkar.* Her $A \subseteq S$ için $A \cup (S \setminus A) = S \in U$. Bu yüzden $A \in U$ ya da $S \setminus A \in U$.

*1'den 2 çıkar.* $G$, $U \subseteq G$ olan bir filtre olsun ve $A \in G$ olsun. $A \notin U$ ise $S \setminus A \in U \subseteq G$ ve $\emptyset = A \cap (S \setminus A) \in G$ olur, bu bir çelişkidir. Bu yüzden $G = U$.

*2'den 1 çıkar.* $U$ maksimal olsun ve $S \setminus A \notin U$ olduğunu varsayalım. $U$'nun her $B$ elemanı $A$ ile kesişir: $B \cap A = \emptyset$ ise $B \subseteq S \setminus A$ ve $S \setminus A \in U$ olurdu. $U$'nun sonlu çoklukta elemanının kesişimi $U$ içindedir. Bu yüzden $U \cup \{A\}$ sonlu kesişim özelliğine sahiptir ve onun ürettiği filtre $U$'yu ve $A$'yı içerir. Maksimallik gereğince bu filtre $U$'dur, dolayısıyla $A \in U$.
:::

::: lean prop:club-ultrafilter-char
:::

::: proposition prop:club-finite-principal (Esas ultrafiltreler)
$S$ üzerinde bir $U$ ultrafiltresi ancak ve ancak sonlu bir küme içeriyorsa esastır. O zaman bir $a \in S$ noktası için $U = \langle \{a\} \rangle$ olur. Özel olarak, sonlu bir küme üzerindeki her ultrafiltre esastır.
:::

::: proof
$U = \langle A \rangle$ bir ultrafiltre olsun ve $a \in A$ olsun. $A$'nın ikinci bir $b$ noktası olsaydı ne $\{a\}$ ne de $S \setminus \{a\}$ kümesi $A$'yı içerirdi. Bu yüzden $A = \{a\}$ ve $A$ sonludur.

Tersine, $A \in U$ sonlu olsun. O zaman $A \ne \emptyset$, dolayısıyla $k \ge 1$ için $A = \{a_1\} \cup \dots \cup \{a_k\}$. @prop:club-ultrafilter-char önermesinin madde 3'ü ve $k$ üzerinde tümevarım gereğince bir $\{a_i\}$ kümesi $U$ içindedir. O zaman $\langle \{a_i\} \rangle \subseteq U$. $\langle \{a_i\} \rangle$ filtresi bir ultrafiltredir, bu yüzden madde 2 gereğince maksimaldir ve $U = \langle \{a_i\} \rangle$.
:::

::: lean prop:club-finite-principal
:::

Yani $n$ noktalı bir kümenin tam olarak $n$ ultrafiltresi vardır. Sonsuz bir küme üzerinde esas olmayan bir ultrafiltre hiçbir sonlu küme içermez, dolayısıyla her sonlu tümleyenli kümeyi içerir: Fréchet filtresini içerir. Sonraki teorem böyle ultrafiltrelerin var olduğunu gösterir. Teorem, Zorn lemması aracılığıyla seçim aksiyomuna ihtiyaç duyar.

::: theorem thm:club-ultrafilter-exists (Ultrafiltre lemması)
Seçim aksiyomunu varsayın. $S$ üzerindeki her $F$ filtresi, $S$ üzerinde bir ultrafiltrenin içinde yer alır.
:::

::: proof
$P$, $S$ üzerinde $F$'yi içeren filtrelerin, kapsama ile sıralanmış kümesi olsun. $P$, $F$'yi içerir. $C$, $P$ içinde bir zincir olsun. $C$ boşsa $F$, $C$'nin bir üst sınırıdır. Değilse $G$, $C$'nin elemanlarının birleşimi olsun. O zaman $G$, $F$'yi içerir, dolayısıyla $S \in G$ ve $\emptyset \notin G$, çünkü $\emptyset$, $C$'nin hiçbir elemanında yoktur. $A \in G$ ve $A \subseteq B$ ise $A$, $C$'nin bir $H$ elemanındadır, dolayısıyla $B \in H \subseteq G$. $A, B \in G$ ise $C$'nin elemanları olan $H_1$ ve $H_2$ için $A \in H_1$ ve $B \in H_2$. $C$ bir zincir olduğundan biri ötekini içerir ve $A \cap B$ büyük olanın içindedir. Bu yüzden $G$ bir filtredir ve $P$ içinde $C$'nin bir üst sınırıdır.

Zorn lemması (@thm:cho-zorn) gereğince $P$'nin maksimal bir $U$ elemanı vardır. $U$'yu içeren her filtre $F$'yi de içerir, dolayısıyla $P$ içindedir ve $U$'ya eşittir. Böylece $U$, $S$ üzerinde maksimal bir filtredir ve @prop:club-ultrafilter-char gereğince bir ultrafiltredir.
:::

::: lean thm:club-ultrafilter-exists
:::

Teoremi $\omega$ üzerindeki Fréchet filtresine uygulayın. Sonuç, her sonlu tümleyenli kümeyi içeren bir $U$ ultrafiltresidir. $\omega \setminus A \in U$ olduğundan $U$ hiçbir sonlu $A$ kümesini içermez. @prop:club-finite-principal gereğince $U$ esas değildir. Aynı yöntem her sonsuz küme üzerinde işler.

İspat, hangi kümelerin $U$ içinde olduğunu söylemez. $E$ çift sayıların kümesi, $\mathcal{F}$ de Fréchet filtresi olsun. $\mathcal{F} \cup \{E\}$ ve $\mathcal{F} \cup \{\omega \setminus E\}$ kümelerinin ikisi de sonlu kesişim özelliğine sahiptir. Dolayısıyla esas olmayan bir ultrafiltre $E$'yi, bir başkası tek sayıları içerir. İspat, Zorn lemması aracılığıyla bir seçim fonksiyonu kullanır ve verilen bir kümenin $U$ içinde olup olmadığına karar veren hiçbir kural vermez. Bu anlamda esas olmayan bir ultrafiltreyi yazamayız: bu kitaptaki her biri @thm:club-ultrafilter-exists teoreminden gelir.

*Sonlu bir küme üzerindeki ultrafiltreler.* Kısım 9.1'deki program ultrafiltreleri de listeler. Her küme hakkında karar veren filtreleri tutar.

::: algorithm alg:club-ultrafilters (Sonlu bir küme üzerindeki ultrafiltreler)
1. girdi: $n \le 4$ olan bir sayı
2. @alg:club-filters içindeki $S = \{0, \dots, n - 1\}$ üzerindeki her $F$ filtresi için:
3. | her $A \subseteq S$ için $A \in F$ ya da $S \setminus A \in F$ ise:
4. | | $F$'yi çıktı olarak verin
:::

Go dilinde, kodu `a` olan kümenin tümleyeninin kodu `full&^a` olur. Burada `full`, $S$'nin kodudur:

```go file=examples/F3/filter/filter.go region=ultra
if !IsFilter(n, f) {
    return false
}
full := uint(1)<<n - 1
for a := uint(0); a <= full; a++ {
    if !f.Has(a) && !f.Has(full&^a) { // neither a nor S \ a
        return false
    }
}
return true
```

$n = 0, \dots, 4$ için program $n$ ultrafiltre bulur. Testler, @prop:club-finite-principal önermesinin söylediği gibi, her birinin elemanlarının kesişiminin tek bir noktası olduğunu kontrol eder.

::: check chk:club-ultrafilters
1. $\{a, b, c\}$ üzerindeki ultrafiltreleri ve her birinin elemanlarını listeleyin.
2. $U$, $\omega$ üzerinde esas olmayan bir ultrafiltre olsun. Şu kümelerden hangileri $U$ içinde olmak zorundadır? (a) $\omega \setminus \{5\}$. (b) $\{n : n \ge 100\}$. (c) Çift sayılar. (d) Asal sayılar.
3. @prop:club-ultrafilter-char önermesinin madde 3'ünün, $\omega$ üzerindeki Fréchet filtresi için sağlanmadığını gösterin.
:::
