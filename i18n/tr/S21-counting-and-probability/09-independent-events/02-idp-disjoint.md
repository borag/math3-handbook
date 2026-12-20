---
title: "Ayrık olmak bağımsız olmak değildir"
source: content/S21-counting-and-probability/09-independent-events/02-idp-disjoint.md
source_hash: "a30f5b52"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

“Ayrık” ve “bağımsız” sözcüklerinin ikisi de iki olayın “birbiriyle ilgisi olmadığını” söylüyor gibi görünür. Oysa anlamları farklıdır. Ayrık olaylar birlikte gerçekleşemez. Bağımsız olaylar birbirinin olasılığını değiştirmez. Bu kısım, olasılıkları pozitif olan olaylar için bu iki özelliğin hiçbir zaman birlikte bulunmadığını gösterir.

## Teorem

::: theorem thm:idp-disjoint (Ayrık olaylar bağımlıdır)
$A$ ve $B$, $P(A) > 0$ ve $P(B) > 0$ olan ayrık olaylar olsun. O zaman $A$ ve $B$ bağımsız değildir.
:::

::: proof
$A$ ve $B$ ayrık olduğu için $A \cap B = \emptyset$ olur, yani $P(A \cap B) = 0$. $P(A) > 0$ ve $P(B) > 0$ olduğu için $P(A) \cdot P(B)$ çarpımı pozitiftir. Böylece $P(A \cap B) \neq P(A) \cdot P(B)$ olur ve olaylar bağımsız değildir.
:::

İspat kısadır ama anlamı güçlüdür. $A$ ve $B$ ayrıksa “$B$ oldu” haberi bize $A$'nın olmadığını söyler. Bu yüzden $P(A \mid B) = 0$ olur, oysa $P(A) > 0$ olur. Bu haber, $A$'nın olasılığını bir haberin değiştirebileceği kadar çok değiştirir.

@fig:idp-square iki durumu gösterir. Bağımsız olaylar kesişmek zorundadır ve kesişimin büyüklüğü doğru olmalıdır.

::: figure fig:idp-square {fig=s21-idp-square width=0.85}
Alanın olasılık olduğu birim karenin iki resmi. Solda: $A$ ve $B$ birbirine değmeyen iki şerittir, bu yüzden $P(A \cap B) = 0$. Sağda: $A$, genişliği $P(A)$ olan düşey bir şerit, $B$ ise yüksekliği $P(B)$ olan yatay bir şerittir. Alanı $P(A) \cdot P(B)$ olan bir dikdörtgende kesişirler, bu yüzden bağımsızdırlar.
:::

## Her iki türden örnekler

::: example ex:idp-even-odd (Ayrık ve bağımlı)
Bir zar atılıyor. “Çift” ve “tek” olayları ayrıktır ve her birinin olasılığı $\frac{1}{2}$'dir. Bu yüzden bağımlıdırlar: $P(\text{çift} \cap \text{tek}) = 0$ ama $\frac{1}{2} \cdot \frac{1}{2} = \frac{1}{4}$. Gerçekten de “tek” haberi, “çift” sorusunun cevabını tamamen belirler.
:::

::: example ex:idp-two-sixes (Bağımsız ve ayrık değil)
İki zar atılıyor. “Kırmızı zar 6 gelir” ve “mavi zar 6 gelir” olayları bağımsızdır (@ex:idp-red-blue). Ayrık değildirler, çünkü ikisi de $(6, 6)$ çıktısında gerçekleşir.
:::

::: example ex:idp-neither (İkisi de değil)
Bir zar atılıyor. “Çift” ve “en çok 3” olayları ayrık değildir, çünkü ikisi de 2 gelince gerçekleşir. Bağımsız da değildirler (@ex:idp-one-die). Pek çok olay çifti bu türdendir.
:::

Böylece olasılıkları pozitif olan çiftlerin üç türü vardır: ayrık (dolayısıyla bağımlı), bağımsız (dolayısıyla ayrık değil) ve ikisi de olmayan. Dördüncü bir tür yoktur.

## Olasılığı 0 ya da 1 olan olaylar

Teorem pozitif olasılıklar ister. Onlar olmadan teorem bozulabilir.

::: proposition prop:idp-trivial (Kesin ve imkânsız olaylar)
$P(Z) = 0$ olan bir $Z$ olayı her $A$ olayından bağımsızdır. $P(S) = 1$ olan bir $S$ olayı her $A$ olayından bağımsızdır.
:::

::: proof
$A \cap Z \subseteq Z$ olduğu için $0 \le P(A \cap Z) \le P(Z) = 0$ olur. Böylece $P(A \cap Z) = 0 = P(A) \cdot P(Z)$ elde edilir. $S$ için tümleyen $S^{c}$'nin olasılığı 0'dır, bu yüzden $A$ ve $S^{c}$ bağımsızdır. @thm:idp-complement gereğince $A$ ve $S$ bağımsızdır.
:::

Demek ki imkânsız olay $\emptyset$, her olayla ayrıktır ve aynı zamanda her olaydan bağımsızdır. İki olay, ancak birinin olasılığı 0 olduğunda hem ayrık hem bağımsız olabilir.

## “Ya da” ve “ve”

Bu iki özellik, iki hesap kuralıyla birlikte gider.

- Ayrık olaylar için toplama kuralı “ya da”yı verir: $P(A \cup B) = P(A) + P(B)$.
- Bağımsız olaylar için çarpma kuralı “ve”yi verir: $P(A \cap B) = P(A) \cdot P(B)$.

Bağımsız olaylarda “ya da” için birleşimin genel kuralı gerekir:
$$ P(A \cup B) = P(A) + P(B) - P(A) \cdot P(B). $$
Başka bir yol tümleyendir: $A \cup B$, ancak ve ancak hem $A$ hem $B$ gerçekleşmezse gerçekleşmez. Bu yüzden @thm:idp-complement gereğince $P(A \cup B) = 1 - P(A^{c}) \cdot P(B^{c})$ olur.

::: example ex:idp-or (İki şut)
İki oyuncu bir kaleye birbirinden bağımsız olarak birer kez şut atıyor. Birincisi 0.6, ikincisi 0.5 olasılıkla gol atıyor. En az birinin gol atma olasılığı
$$ 1 - 0.4 \cdot 0.5 = 0.8 = 0.6 + 0.5 - 0.3. $$
$0.6 + 0.5 = 1.1$ toplamı 1'den büyüktür. Bu, toplama kuralının burada geçerli olmadığını gösterir.
:::

::: pitfall pit:idp-exclusive (Çarpmanız gerekirken toplamak)
İki hata sık görülür. Birincisi, “ya da” için bağımsız olayların olasılıklarını toplamaktır. İkincisi, “ve” için ayrık olayların olasılıklarını çarpmaktır. Birincisi fazla büyük, bazen 1'den büyük cevaplar verir. İkincisi, gerçek cevabın 0 olduğu yerde pozitif bir cevap verir. Bir kuralı kullanmadan önce sorun: iki olay birlikte gerçekleşebilir mi? Bir olay ötekinin olasılığını değiştirir mi?
:::

::: check chk:idp-disjoint
1. $P(A) = 0.3$ ve $P(B) = 0.4$. $A$ ve $B$ ayrık olduğunda ve bağımsız olduğunda $P(A \cup B)$ değerini ayrı ayrı bulun.
2. Bir kart çekiliyor. “Kupa” ve “maça” bağımsız mıdır?
3. $P(A) = 0.6$ ve $P(B) = 0.7$ olan iki bağımsız olay ayrık olabilir mi? Teoremi kullanmayan bir gerekçe verin.
:::
