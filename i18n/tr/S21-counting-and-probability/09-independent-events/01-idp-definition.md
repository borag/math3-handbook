---
title: "Haber hiçbir şeyi değiştirmediğinde"
source: content/S21-counting-and-probability/09-independent-events/01-idp-definition.md
source_hash: "f819e834"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kırmızı bir zar ile mavi bir zar atın. “Kırmızı zar 6 geldi” haberi mavi zarın olasılıklarını değiştirmez: mavi zarın 6 gelme olasılığı hâlâ $\frac{1}{6}$ olur. Bölüm 8'in diliyle $P(\text{mavi } 6 \mid \text{kırmızı } 6) = P(\text{mavi } 6)$ olur. Böyle olaylara bağımsız denir. Bu kısım tanımı verir ve bağımsızlığın nasıl sınandığını gösterir.

## Tanım

$P(A \mid B) = P(A)$ ise çarpma kuralı $P(A \cap B) = P(B) \cdot P(A \mid B) = P(A) \cdot P(B)$ sonucunu verir. Bu çarpım biçimini tanım olarak alırız. Çarpım biçimi $A$ ve $B$ için simetriktir ve $P(B) > 0$ koşulunu gerektirmez.

::: definition def:idp-independent (Bağımsız olaylar) {lean="none: the school form of ProbabilityTheory.IndepSet for two events of a finite probability space"}
İki $A$ ve $B$ olayı için şu eşitlik sağlanıyorsa bu olaylara **bağımsız** denir:
$$ P(A \cap B) = P(A) \cdot P(B). $$
Bağımsız olmayan olaylara bağımlı denir.
:::

::: theorem thm:idp-news (Bağımsızlık ve haber)
$P(B) > 0$ olsun. O zaman $A$ ve $B$, ancak ve ancak $P(A \mid B) = P(A)$ ise bağımsızdır.
:::

::: proof
Bölüm 8'deki tanıma göre $P(A \mid B) = \frac{P(A \cap B)}{P(B)}$. Bu oran, ancak ve ancak $P(A \cap B) = P(A) \cdot P(B)$ ise $P(A)$'ya eşittir.
:::

Demek ki bağımsızlık şu anlama gelir: $B$'nin olduğu haberi $A$'nın olasılığını değiştirmez. Simetri sayesinde, ayrıca $P(A) > 0$ ise $A$'nın olduğu haberi de $B$'nin olasılığını değiştirmez.

## Bağımsızlığı sınamak

İki olayı sınamak için $P(A)$, $P(B)$ ve $P(A \cap B)$ sayılarını hesaplayın ve $P(A \cap B)$ değerini çarpımla karşılaştırın. Hikâyeden edindiğimiz izlenim, sınamanın yerini tutmaz. Birbirine bağlı görünen bazı olaylar bağımsızdır, ayrı görünen bazıları ise değildir.

::: example ex:idp-red-blue (İki zar)
$A$ “kırmızı zar 6 geldi”, $B$ “mavi zar 6 geldi” olayı olsun. O zaman $P(A) = P(B) = \frac{6}{36} = \frac{1}{6}$ ve $A \cap B = \{(6, 6)\}$ olduğundan $P(A \cap B) = \frac{1}{36} = \frac{1}{6} \cdot \frac{1}{6}$. Olaylar bağımsızdır.
:::

::: example ex:idp-sum-seven (7 toplamı ve kırmızı altı)
$A$ “kırmızı zar 6 geldi”, $S_7$ “toplam 7” olayı olsun. Toplama iki zar da katılır, bu yüzden bir bağ bekleyebiliriz. Ama $P(S_7) = \frac{6}{36} = \frac{1}{6}$ ve $A \cap S_7 = \{(6, 1)\}$ olduğundan
$$ P(A \cap S_7) = \frac{1}{36} = \frac{1}{6} \cdot \frac{1}{6} = P(A) \cdot P(S_7). $$
Olaylar bağımsızdır (@fig:idp-grid). Kırmızı zar ne gösterirse göstersin, mavi zarın tek bir sayısı toplamı 7 yapar. Şimdi “toplam 8” olayını, yani $S_8$'i alalım; $P(S_8) = \frac{5}{36}$ olur. O zaman $A \cap S_8 = \{(6, 2)\}$ olur ve $\frac{1}{36}$ ile $\frac{1}{6} \cdot \frac{5}{36} = \frac{5}{216}$ eşit değildir. Bu olaylar bağımlıdır: kırmızı 1, toplamın 8 olmasını imkânsız kılar, kırmızı 6 ise kılmaz.
:::

::: figure fig:idp-grid {fig=s21-idp-grid width=0.55}
Kırmızı altı, 6 hücrelik sağ sütundur. 7 toplamı 6 hücrelik köşegendir, 8 toplamı ise 5 hücrelik köşegendir. Sütun her köşegenle bir hücrede kesişir. Bir hücre, 7 köşegeninin $\frac{1}{6}$'idir; bu, sütunun tablodaki payıyla aynıdır. Ama 8 köşegeninin $\frac{1}{5}$'idir.
:::

Çıktı tablosunda sütun, $S_7$ olayının içinde tablonun tamamındaki payıyla aynı payı tutar. $S_8$ olayında ise daha büyük bir pay tutar.

::: example ex:idp-one-die (Bir zarın iki olayı)
Bir zar atılıyor. $E$ “çift” $= \{2, 4, 6\}$ ve $L$ “en çok 4” $= \{1, 2, 3, 4\}$ olsun. O zaman $E \cap L = \{2, 4\}$ ve
$$ P(E \cap L) = \frac{2}{6} = \frac{1}{3} = \frac{1}{2} \cdot \frac{2}{3} = P(E) \cdot P(L). $$
Yani $E$ ve $L$ tek bir atıştan gelseler de bağımsızdır. “En çok 3” $= \{1, 2, 3\}$ için sınama tutmaz: $P(E \cap \{1, 2, 3\}) = \frac{1}{6}$ ama $\frac{1}{2} \cdot \frac{1}{2} = \frac{1}{4}$.
:::

::: example ex:idp-cards (As ve kupa)
52 kartlık bir desteden bir kart çekiliyor. “As” ve “kupa” olayları bağımsızdır: $P(\text{kupa ası}) = \frac{1}{52} = \frac{1}{13} \cdot \frac{1}{4}$. Sözle: kupalar arasında asların payı olan $\frac{1}{13}$, destedeki asların payıyla aynıdır.
:::

## Tabloda bağımsızlık

Bir sıklık tablosunda sınama, bir hücrenin payını satırının ve sütununun paylarının çarpımıyla karşılaştırır.

::: example ex:idp-table (Gözlük ve sol el)
200 öğrencili bir okulda 60 öğrenci gözlük takıyor, 20 öğrenci solak ve 6 öğrenci hem gözlük takıyor hem solak. Rastgele bir öğrenci seçiliyor. O zaman şu eşitlik geçerlidir:
$$ P(\text{gözlük}) \cdot P(\text{solak}) = \frac{60}{200} \cdot \frac{20}{200} = 0.3 \cdot 0.1 = 0.03 = \frac{6}{200} = P(\text{gözlük} \cap \text{solak}). $$
İki olay bağımsızdır. Sözle: solak öğrencilerin $\%30$'u gözlük takıyor, bu da bütün okuldaki payla aynıdır.
:::

Gerçek veriler hemen hemen hiçbir zaman tam bir çarpım vermez. Bir anket hem gözlük takan hem solak olan 6 değil 7 öğrenci bulursa, tek bir öğrenciye bakarak bir bağ olduğunu ileri sürmeyiz. Bir farkın tesadüf olamayacak kadar büyük olup olmadığına karar vermek, istatistiğin sorusudur.

## Tümleyenler

$A$ ve $B$ bağımsızsa “$B$ olmadı” haberi de $A$'nın olasılıklarını değiştirmemelidir. Sıradaki teorem bunu söyler.

::: theorem thm:idp-complement (Bağımsızlık ve tümleyenler)
$A$ ve $B$ bağımsızsa $A$ ve $B^{c}$ bağımsızdır, $A^{c}$ ve $B$ bağımsızdır ve $A^{c}$ ve $B^{c}$ bağımsızdır.
:::

::: proof
$A \cap B$ ve $A \cap B^{c}$ olayları ayrıktır ve birleşimleri $A$'dır. Bu yüzden
$$ P(A \cap B^{c}) = P(A) - P(A \cap B) = P(A) - P(A) \cdot P(B) = P(A) \cdot (1 - P(B)) = P(A) \cdot P(B^{c}). $$
Yani $A$ ve $B^{c}$ bağımsızdır. Aynı akıl yürütme, $A$ ile $B$'nin rolleri değiştirilince, $A^{c}$ ve $B$'nin bağımsız olduğunu gösterir. İlk adımı bağımsız $A^{c}$ ve $B$ ikilisine uygulayın: $A^{c}$ ve $B^{c}$ de bağımsızdır.
:::

::: pitfall pit:idp-story (Bağımsızlık sayılarla ilgili bir özelliktir)
“Olaylar farklı zarlardan geliyor, bu yüzden bağımsızdır” bir model seçmek için iyi bir gerekçedir. Ama verilen bir modelde bağımsızlık üç sayıyla ilgili bir özelliktir ve yalnızca sınama bunu belirler. @ex:idp-sum-seven ve @ex:idp-one-die, birbirine bağlı görünen bağımsız olayları gösterir. Bir problem size olasılıkları veriyorsa onları sınayın. Bir problem olayların bağımsız olduğunu söylüyorsa çarpabilirsiniz.
:::

::: check chk:idp-definition
1. Bir zar atılıyor. “Çift” ve “en az 5” bağımsız mıdır?
2. Bir kart çekiliyor. “Papaz” ve “siyah” bağımsız mıdır? “Papaz” ve “resimli kart” bağımsız mıdır?
3. $A$ ve $B$ bağımsızdır, $P(A) = 0.3$ ve $P(B) = 0.6$. $P(A \cap B)$, $P(A \cup B)$ ve $P(A \cap B^{c})$ değerlerini bulun.
4. 25 kişilik bir sınıfta 10 öğrenci bir çalgı çalıyor, 10 öğrenci spor yapıyor ve 2 öğrenci ikisini birden yapıyor. Rastgele seçilen bir öğrenci için bu iki olay bağımsız mıdır?
:::
