---
title: Terazi
source: content/S11-expressions-and-equations/05-balance/02-balance-scales.md
source_hash: "65379d0d"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: "Bora Gonul"
---

Bir terazi iki ağırlığı karşılaştırır. Bir kefeye ağırlığı bilinmeyen bir kutu koyun ve bu ağırlığa $x$ deyin. Yanına da birer kilogramlık birimler koyun. @fig:bal-level içindeki terazinin sol kefesinde iki kutu ve 3 birim vardır, bu yüzden sol tarafın ağırlığı $2x + 3$ olur. Sağ kefede 9 birim vardır. Her kutu 3 kilogram gelirse sol tarafın ağırlığı $2 \cdot 3 + 3 = 9$ olur ve terazi dengede kalır.

::: figure fig:bal-level {fig=s11-bal-level width=0.5}
Her kutu 3 geldiğinde $2x + 3 = 9$ denkleminin terazisi. İki kefe de 9 gelir, bu yüzden terazinin kolu yatay durur.
:::

Dengedeki bir terazi, doğru bir denkleme karşılık gelir. Her kefe denklemin bir tarafıdır ve iki tarafın değeri aynı olduğunda terazi dengededir. Böylece $2x + 3 = 9$ denklemi şu soruyu sorar: kutunun ağırlığı $x$ hangi değeri alırsa terazi dengede olur?

## Yanlış bir sayı terazinin dengesini bozar

Bir kutu 2 kilogram gelirse sol tarafın ağırlığı $7$, sağ tarafın ağırlığı $9$ olur. Daha ağır olan sağ kefe aşağı iner. Bir kutu 4 kilogram gelirse sol tarafın ağırlığı $11$ olur ve sol kefe aşağı iner. @fig:bal-tilt iki teraziyi de gösterir.

::: figure fig:bal-tilt {fig=s11-bal-tilt width=0.85}
Yanlış bir ağırlıkla $2x + 3 = 9$ denkleminin terazisi. (a)'da her kutu 2 gelir ve sağ kefe daha ağırdır. (b)'de her kutu 4 gelir ve sol kefe daha ağırdır.
:::

Dengesi bozulmuş bir terazi, o sayı için yanlış olan bir denkleme karşılık gelir. Çok küçük bir sayı da çok büyük bir sayı da terazinin dengesini bozar, ama zıt yönlerde. Bu, çözümü hangi yönde aramanız gerektiğini söyler.

## Her iki kefeden de aynı şeyi alın

$2x + 3 = 9$ denklemini tahmin etmeden terazi üzerinde çözebilirsiniz. Terazi dengededir. Sol kefeden 3 birim, sağ kefeden de 3 birim alırsanız iki kefe de aynı ağırlığı kaybeder. Böylece terazi, @fig:bal-take-away içindeki gibi dengede kalır.

::: figure fig:bal-take-away {fig=s11-bal-take-away width=0.85}
(a)'da üzeri çizili birimler her iki kefeden de alınır: soldan 3, sağdan 3. Geriye kalan (b) terazisi hâlâ dengededir ve $2x = 6$ olduğunu gösterir.
:::

Şimdi iki kutu 6 birimi dengeliyor. Her kefedekilerin yarısını alın: solda bir kutu, sağda 3 birim kalır. İki kefedekilerin de yarısını alırsanız terazi yine dengede kalır. @fig:bal-halve, $x = 3$ olarak okunan son teraziyi gösterir.

::: figure fig:bal-halve {fig=s11-bal-halve width=0.85}
(a)'da iki kutu 6 birimi dengeler. (b)'de her kefedekilerin yarısı alınır: bir kutu 3 birimi dengeler, yani her kutu 3 gelir.
:::

Terazi bize dengesini koruyan iki hamle verir.

- Her iki kefeden de aynı ağırlığı alın ya da her iki kefeye de aynı ağırlığı koyun.
- Her iki kefedekileri de aynı sayıda eşit parçaya ayırın ve birer parçayı bırakın.

Her hamle denklemi daha kısa bir denkleme dönüştürür. Bilinmeyen bir kefede, diğerindeyse yalnızca birimler olduğunda cevabı okuyabilirsiniz.

::: example ex:bal-opening (Un torbaları)
Pazarcının bulmacasını çözün: $3x + 4 = x + 10$. @fig:bal-steps her adımı bir terazi üzerinde gösterir.

Adım 1. Her kefeden bir torba alın. O zaman $2x + 4 = 10$ olur.

Adım 2. Her kefeden 4 birim alın. O zaman $2x = 6$ olur.

Adım 3. Her iki kefedekilerin de yarısını alın. O zaman $x = 3$ olur.

Adım 4. İlk denklemde kontrol edin: $3 \cdot 3 + 4 = 13$ ve $3 + 10 = 13$.

Bir torba 3 kilogram gelir.
:::

::: figure fig:bal-steps {fig=s11-bal-steps width=0.95}
Pazarcının bulmacası, dengedeki dört terazi olarak. Her terazide üzeri çizili nesneler, bir sonraki teraziyi elde etmek için her iki kefeden de alınır. (c)'den (d)'ye geçerken her iki kefedekilerin de yarısı alınır.
:::

1\. adımda her iki kefeden de birer kutu aldık. Kutunun ağırlığı bilinmiyor ama iki kefedeki ağırlığı aynıdır. Bu yüzden, her iki taraftan da aldığımız sürece bilinmeyen bir ağırlığı çıkarabiliriz.

## Terazinin sınırı

Bir terazide yalnızca pozitif ağırlıklar bulunabilir. $x + 5 = 2$ denklemine bakın. Her iki kefeden de 5 birim alırsanız sağ kefenin 5 birim kaybetmesi gerekir ama onda yalnızca 2 birim vardır. Çözüm $x = -3$'tür, çünkü $-3 + 5 = 2$. Hiçbir kutu $-3$ kilogram gelemeyeceği için terazi bunu gösteremez. Hamleler denklem üzerinde yine de işe yarar: her iki taraftan da 5 çıkarırız ve $x = 2 - 5 = -3$ elde ederiz. Terazi, hamleler için bir rehberdir. Hamlelerin doğru olduğunun ispatı sayıları kullanır ve @sec:equivalent-equations içinde yer alır.

::: pitfall pit:bal-one-pan (İki tarafı da değiştirin)
Bir öğrenci $2x + 3 = 9$ denklemini çözerken bir sonraki satıra $2x = 9$ yazar. Öğrenci sol kefeden 3 birim almış, sağ kefeden hiçbir şey almamıştır, bu yüzden terazinin dengesi bozulur. Yeni denklemin çözümü farklıdır, $4.5$; bu sayı da $2x + 3 = 9$ denklemini sağlamaz. Her hamle iki tarafa da uygulanmalıdır. Cevabınızı ilk denklemde kontrol edin: $2 \cdot 4.5 + 3 = 12 \ne 9$.
:::

::: check chk:bal-scales
1. Bir terazinin sol kefesinde 4 kutu ve 2 birim, sağ kefesinde 2 kutu ve 8 birim var. Denklemi yazın.
2. 1\. sorudaki denklemi her iki kefede hamleler yaparak çözün. Cevabınızı kontrol edin.
3. 1\. sorudaki denklem için, her kutu 1 gelirse hangi kefe aşağı iner?
:::
