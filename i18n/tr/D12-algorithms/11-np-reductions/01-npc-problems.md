---
title: Problemler ve kodlamalar
source: content/D12-algorithms/11-np-reductions/01-npc-problems.md
source_hash: "ac0a357b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Karar problemleri

En kısa yollar için bir algoritma bir yol döndürür, en büyük akışlar için bir algoritma da bir akış döndürür. Problemlerin zorluğunu karşılaştırmak için cevabı evet ya da hayır olan sorular sormak daha kolaydır. “$G$ çizgesinin $k$ köşeli bir kliği var mı?” böyle bir sorudur. Girdisi $(G, k)$ ikilisidir ve cevap bu ikiliye bağlıdır.

Bir algoritma girdisini bir bit dizgisi olarak görür. $\{0, 1\}^*$, bütün sonlu bit dizgilerinin kümesi olsun; boş dizgiyi $\varepsilon$ ile gösterelim. Bir $x$ dizgisinin uzunluğunu $|x|$ ile yazın.

::: definition def:npc-decision-problem (Karar problemi)
Bir $L \subseteq \{0, 1\}^*$ kümesine **karar problemi** (decision problem) denir. $x \in L$ ise $x$ dizgisi $L$'nin bir evet örneğidir, değilse bir hayır örneğidir. Bir algoritma her $x$ girdisinde duruyor ve $x \in L$ olduğunda 1, $x \notin L$ olduğunda 0 çıktısı veriyorsa, bu algoritma $L$'ye karar verir.
:::

::: lean def:npc-decision-problem
:::

Bir dizgi kümesine dil de denir. Bu bölümün problemlerinin büyük harflerle yazılmış adları vardır. İşte ilk dördü.

- CLIQUE: $G$ çizgesinin $k$ köşeli bir kliği olacak biçimdeki $(G, k)$ ikilileri.
- INDEPENDENT-SET: $G$ çizgesinin $k$ köşeli bir bağımsız kümesi olacak biçimdeki $(G, k)$ ikilileri.
- HAM-CYCLE: Hamilton döngüsü olan çizgeler.
- SUBSET-SUM: En az bir $S \subseteq \{1, \dots, n\}$ için $\sum_{i \in S} a_i = t$ olacak biçimdeki doğal sayı listeleri $(a_1, \dots, a_n, t)$.

Her problem, bir nesnenin var olup olmadığını sorar: bir klik, bir döngü, bir alt küme. Karar biçimi çok az şey kaybettirir. Bir optimizasyon problemi, $G$'nin $k$ köşeli bir kliği olacak biçimdeki en büyük $k$ değerini ister. Karar problemi için bir algoritma buna, $k = n, n - 1, \dots$ için en çok $n$ soruyla ya da ikili aramayla yaklaşık $\log_2 n$ soruyla cevap verir. @sec:npc-complete kısmında kliğin kendisi de birkaç sorudan elde edilir.

## Kodlamalar

Bir çizge bir bit dizgisi değildir. Önce bir bit dizgisi olarak yazılması gerekir.

::: definition def:npc-encoding (Kodlama)
Birebir bir $e: I \to \{0, 1\}^*$ dönüşümüne, $I$ örnekler kümesinin bir **kodlama**sı (encoding) denir. Bir $i$ örneğinin $e$ altındaki büyüklüğü $|e(i)|$'dir. $I$'nın $e$ altındaki problemi, evet örnekleri $i$ için $e(i)$ dizgilerinin kümesidir.
:::

::: lean def:npc-encoding
:::

Köşeleri $0, \dots, n - 1$ olan bir çizgenin birkaç doğal kodlaması vardır. Komşuluk matrisi, satır satır yazılan $n^2$ bit verir. Bir ayrıt listesi önce $n$'yi yazar, sonra her ayrıtı ikili düzende bir sayı çifti olarak yazar; $m$ ayrıt için $O((m + 1) \log (n + 1))$ bit gerekir. Hiçbir örneğin kodu olmayan bir dizgiye de cevap verilmelidir. Anlaşmaya göre bu tür dizgiler hayır örnekleridir ve bir algoritma bunları biçim denetimiyle bulur.

Bir sayının büyüklüğü daha önemlidir. $t \ge 1$ için $t$ sayısı ikili düzende $\lfloor \log_2 t \rfloor + 1$ bit, birli düzende ise $t$ simge tutar; birli düzendeki kod $1^t$ dizgisidir. Bölüm 8'de alt küme toplamı için tablo $O(nt)$ adım alır (@def:dyp-pseudo-polynomial). Birli düzendeki bir girdi için bu, büyüklüğe göre polinomdur, çünkü büyüklük en az $n + t$'dir. İkili düzendeki bir girdi için büyüklük yaklaşık $n \log_2 t$'dir. O zaman $N$ büyüklüğündeki bir girdi için $t$, $2^{\sqrt N}$ olabilir ve tablo üstel zaman alır. Bir adım sayısı, girdinin kodlamasını belirtmelidir.

## Polinom ilişkili kodlamalar

Her kod diğerine hızla dönüştürülebiliyorsa iki kodlama birbirinin yerine kullanılabilir.

::: definition def:npc-related (Polinom ilişkili kodlamalar)
$I$'nın $e$ ve $e'$ kodlamaları, $e(i)$'den $e'(i)$'yi ve $e'(i)$'den $e(i)$'yi girdilerinin uzunluğuna göre polinom zamanda hesaplayan algoritmalar varsa polinom ilişkili kodlamalardır.
:::

::: lean def:npc-related
:::

Komşuluk matrisi ile ayrıt listesi polinom ilişkilidir. Matristen, $n^2$ eleman üzerinde bir döngü listeyi yazar. Listeden, ayrıtlar üzerinde bir döngü matrisi $O(n^2 + m \log n)$ adımda doldurur. İkili ve birli düzenler polinom ilişkili değildir, çünkü $t$'nin birli kodunun uzunluğu $t$'dir ve bu, ikili kodun uzunluğuna göre üsteldir.

::: proposition prop:npc-encodings (Kodlamalar polinom zamanı değiştirmez) {lean="none: the proof composes two machines, and Mathlib has no composition of machines with several stacks"}
$e$ ve $e'$, $I$'nın polinom ilişkili kodlamaları olsun. Bir algoritma probleme $e'$ altında polinom zamanda karar veriyorsa, bir algoritma ona $e$ altında da polinom zamanda karar verir.
:::

::: proof
$C$, $e(i)$'yi en çok $p(|e(i)|)$ adımda $e'(i)$'ye dönüştürsün. $A$ da probleme $e'$ altında en çok $q(|e'(i)|)$ adımda karar versin; $p$ ve $q$ katsayıları negatif olmayan polinomlardır. Önce $C$'yi, sonra çıktısı üzerinde $A$'yı çalıştırın ve $n = |e(i)|$ olsun. $C$'nin her adımı $O(\log n)$ bitlik en çok bir kelime yazar, bu yüzden çıktısı bir $r$ polinomu için en çok $r(n)$ bittir. Böylece süre en çok $p(n) + q(r(n))$'dir ve bu, $n$'ye göre bir polinomdur. Cevap doğrudur, çünkü $A$, aynı örneğin kodu olan $e'(i)$ için cevap verir.
:::

Demek ki polinom zamanlı algoritması olan problemlerin sınıfı, kodlamalar polinom ilişkili olduğu sürece kodlamaya bağlı değildir. Bu bölümün bütün kodlamaları bu türdendir ve sayılar ikili düzende yazılır. Bölümün geri kalanında bir $G$ çizgesinin kodu için $G$, bir ikilinin kodu için $(G, k)$ yazılır.

::: check chk:npc-problems
1. Köşeleri 0, 1, 2 ve ayrıtları 01 ile 12 olan yolun komşuluk matrisi kodunu yazın.
2. Bir çizgenin $n$ köşesi ve $m$ ayrıtı var. $m$'nin hangi değerleri için ayrıt listesi matristen daha kısadır?
3. Her $a_i$ ve $t$ en çok $n^2$ olan girdiler için alt küme toplamı tablosu polinom zamanlı bir algoritma mıdır?
:::
