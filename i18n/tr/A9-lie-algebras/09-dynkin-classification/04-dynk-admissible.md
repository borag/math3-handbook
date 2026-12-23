---
title: "Kabul edilebilir kümeler"
source: content/A9-lie-algebras/09-dynkin-classification/04-dynk-admissible.md
source_hash: "4886e58a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi uzunlukları unutup yalnızca açıları tutuyoruz. Bu, okları kaldırır ve geriye kalan soru bir Öklid geometrisi sorusudur.

## Aralarında az sayıda açı mümkün olan birim vektörler

::: definition def:dynk-admissible (Kabul edilebilir küme)
Bir Öklid uzayında, uzunluğu $1$ olan vektörlerin sonlu ve doğrusal bağımsız bir $U$ kümesi, $U$ içindeki bütün $u \neq v$ için aşağıdaki koşulu sağlıyorsa ona **kabul edilebilir küme** (admissible set) denir:
$$ (u, v) \in \left\{0, \ -\tfrac12, \ -\tfrac{\sqrt2}{2}, \ -\tfrac{\sqrt3}{2}\right\} . $$
Çizgesinin köşeleri $U$'nun elemanlarıdır ve $u$ ile $v$ arasında $4(u, v)^2$ ayrıt vardır.
:::

::: lean def:dynk-admissible
:::

Demek ki iki köşe $0$, $1$, $2$ ya da $3$ ayrıtla birleştirilmiştir. $\alpha_1, \dots, \alpha_n$, $\Phi$'nin bir tabanı olsun. (B1), @lem:rsys-obtuse ve @prop:rsys-pairs gereğince $\alpha_i/|\alpha_i|$ vektörleri kabul edilebilir bir küme oluşturur. Çizgesi, tabanın Coxeter çizgesidir.

Hangi çizgeler kabul edilebilir kümelere aittir? Vektörler bağımsızdır, dolayısıyla sıfırdan farklı bir katsayısı olan her bileşimlerinin uzunluğu pozitiftir. Bir çizgenin çok fazla ayrıtı varsa, uzunluğu sıfır ya da sanal olacak bir bileşim bulabiliriz. Aşağıdaki kurallar, bileşimin iyi seçimlerinden gelir.

::: lemma lem:dynk-admissible-rules (Kabul edilebilir kümeler için kurallar) {lean="none: a geometric argument on admissible sets with long case work; Mathlib does not state it"}
$U$, $n \geq 1$ elemanlı ve çizgesi $\Gamma$ olan kabul edilebilir bir küme olsun.

1. $U$'nun her alt kümesi kabul edilebilirdir. Çizgesi, $\Gamma$'nın bu köşeler üzerindeki parçasıdır.
2. Birleştirilmiş köşe çiftlerinin sayısı $n$'den küçüktür.
3. $\Gamma$'da döngü yoktur; burada bir döngünün en az üç farklı köşesi vardır.
4. Çift katlı ayrıt iki, üç katlı ayrıt üç sayılmak üzere, her köşede en çok üç ayrıt vardır.
5. $v_1, \dots, v_k \in U$ tekli ayrıtlardan oluşan bir zincir olsun: $1 \leq i < k$ için $v_i$ ile $v_{i+1}$ tek bir ayrıtla birleştirilmiştir. Bu $k$ vektörün yerine tek bir $v = v_1 + \dots + v_k$ vektörünü koyun. Yeni küme kabul edilebilirdir. Çizgesi, zincirin tek bir $v$ köşesine büzülmesiyle $\Gamma$'dan elde edilir ve zincirden başka bir $u$ köşesine giden her ayrıt, $v$'den $u$'ya giden bir ayrıt olur.
:::

::: proof
1. Bütün koşullar yalnızca alt kümenin elemanlarıyla ilgilidir.

2. $U$ doğrusal bağımsız olduğundan $w = \sum_{u \in U} u$ vektörü $0$ değildir. Demek ki
$$ 0 < (w, w) = n + \sum_{\{u, u'\}} 2(u, u'), $$ {#eq:dynk-sum-length}
burada toplam, farklı elemanların çiftleri üzerinden alınır. Birleştirilmiş bir çift için $2(u, u') \leq -1$'dir, öteki çiftler için $0$'dır. Demek ki birleştirilmiş çiftlerin sayısı $n$'den azdır.

3. Bir döngünün $k$ köşesi, 1. kural gereğince kabul edilebilir bir küme oluşturur. Bu kümede en az $k$ birleştirilmiş çift vardır ve bu, 2. kuralla çelişir.

4. $v_1, \dots, v_k$, $u$ ile birleştirilmiş köşeler olsun. 3. kural gereğince bunların hiçbir ikisi birleştirilmiş değildir, çünkü $u, v_i, v_j$ bir döngü oluştururdu. Demek ki $v_1, \dots, v_k$ ortonormaldir. $u$ bunların gerdiği uzayda olmadığından, bu uzaya ortogonal izdüşümü $u$'dan kısadır. Demek ki $\sum_i (u, v_i)^2 < (u, u) = 1$'dir. $u$'daki ayrıtların sayısı $\sum_i 4(u, v_i)^2 < 4$'tür.

5. Yeni küme doğrusal bağımsızdır. 3. kural gereğince $j > i + 1$ olan $v_i$ ve $v_j$ köşeleri birleştirilmiş değildir, çünkü aralarındaki zincir kapanıp bir döngü olurdu. Demek ki $(v, v) = k + 2(k - 1)(-\tfrac12) = 1$'dir. $u \in U$ zincirin dışında olsun. $u$, zincirin iki köşesiyle birleştirilmiş olsaydı bir döngü olurdu. Demek ki $u$ en çok bir $v_i$ ile birleştirilmiştir. O zaman $(u, v) = (u, v_i)$'dir, ya da böyle bir köşe yoksa $(u, v) = 0$'dır. Her iki durumda da bu, dört sayıdan biridir ve $u$'nun $v$'ye giden ayrıtları zincire giden ayrıtlarıyla aynıdır.
:::

@fig:dynk-contraction içindeki resim, son iki kuralın birlikte nasıl çalıştığını gösterir. Bir çizge, her köşesinde 4. kuralı sağlayabilir. Bir zinciri büzersek uçlarındaki ayrıtlar aynı köşede buluşur ve bunlar çok fazla olabilir.

::: figure fig:dynk-contraction {fig=a9-dynk-contraction width=0.95}
5\. kural: soldaki tekli ayrıtlardan oluşan $v_1, v_2, v_3$ zinciri, sağda tek bir $v = v_1 + v_2 + v_3$ köşesine büzülür. $a$, $b$, $c$ ve $d$ köşelerine giden ayrıtlar kalır ve $v$'nin dört ayrıtı olur. Demek ki 4. kural gereğince iki çizgeden hiçbiri kabul edilebilir bir kümeye ait değildir.
:::

## Yasak çizgeler

@fig:dynk-forbidden içindeki resim, kuralları bozan dört çizge gösterir.

::: figure fig:dynk-forbidden {fig=a9-dynk-forbidden width=1}
Hiçbir kabul edilebilir kümenin çizgesi olmayan dört çizge: (a) bir döngü, (b) dört ayrıtlı bir köşe, (c) iki dallanma noktası, (d) iki çift katlı ayrıt. (c) ve (d)'de renkli zincir, dört ayrıtlı bir köşeye büzülür.
:::

::: example ex:dynk-forbidden (Dört yasak çizge)
@fig:dynk-forbidden içindeki çizgeler şu nedenlerle uygun değildir.

- Bir döngü 3. kuralla çelişir.
- Dört tekli ayrıtı olan bir köşe 4. kuralla çelişir. İki çift katlı ayrıtı olan ya da bir üç katlı ayrıtı ve bir ayrıtı daha olan bir köşe de öyledir.
- Dallanma noktası, üç komşusu olan bir köşedir. Aralarında yalnızca tekli ayrıtlar bulunan iki dallanma noktası varsa, birbirine en yakın olan ikisini alın. Aralarındaki zincirin her iki ucunda ikişer ayrıt daha vardır. 5. kurala göre onu dört ayrıtlı bir köşeye büzeriz ve bu, 4. kuralla çelişir.
- İki çift katlı ayrıt varsa, birbirine en yakın olan ikisini alın ve aralarındaki zinciri büzün. İki çift katlı ayrıtı olan, yani yine dört ayrıtlı bir köşe elde ederiz.
:::

Çelişkiyi tek bir vektörde de görebiliriz. $u$'nun, tekli ayrıtlarla birleştirildiği ve hiçbir ikisi birleştirilmiş olmayan dört $v_1, \dots, v_4$ komşusu olsun. O zaman
$$ (2u + v_1 + v_2 + v_3 + v_4, \ 2u + v_1 + v_2 + v_3 + v_4) = 4 + 4 + 2 \cdot 2 \cdot 4 \cdot (-\tfrac12) = 0 . $$
Ama vektörler bağımsızsa $2u + v_1 + v_2 + v_3 + v_4 \neq 0$'dır. @exr:dynk-rules alıştırması her yasak çizge için böyle bir vektör bulur ve bu, ikinci bir ispat verir.

Kurallar, yanlış olan her çizgeyi dışlamaz. Çift katlı ayrıtı ikinci ile üçüncü köşe arasında olan beş köşeli bir zincir beş kuralın hepsini sağlar. Üç uzun kolu olan bir dallanma noktası da öyledir. Bu iki biçim için bir açının kesin değerine ihtiyacımız vardır ve sonraki kısım onu hesaplar.

::: check chk:dynk-admissible
1. Kabul edilebilir bir kümede $u$ ile $v$ arasında üç katlı bir ayrıt vardır ve kümenin çizgesi bağlantılıdır. Kümenin kaç elemanı vardır?
2. 2\. kuralı kullanarak, $n$ elemanlı ve $n - 1$ birleştirilmiş çifti olan kabul edilebilir bir kümenin çizgesinin bağlantılı olduğunu gösterin.
3. Çift katlı ayrıtı ve dallanma noktası olan bağlantılı bir çizgenin kabul edilebilir bir kümenin çizgesi olmadığını, bir zinciri büzerek gösterin.
:::
