---
title: Tuhaf bir saat
source: content/F13-proof-theory/03-ordinal-notations/07-onot-pathological.md
source_hash: "d2dd83b9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 4, kodlar için iniş ilkesinin $\mathsf{PA}$'nın tutarlılığını ispatladığını gösterecek. Bu, işi $\varepsilon_0$'ın büyüklüğü yapıyormuş gibi görünür: Daha uzun bir iyi sıralama daha güçlü bir ilkedir. Bu kısım büyüklüğün belirleyici olmadığını gösterir. $0, 1, 2, \dots$ diye sayan bir saatin tipi, sonsuz tiplerin en küçüğüdür. Bu tipte öyle bir saat kurarız ki onun için iniş ilkesi de $\mathsf{PA}$'nın tutarlılığını ispatlar.

## Kuruluş

$P(n)$, “$n$'ye kadar hiçbir sayı, $\mathsf{PA}$ içinde bir çelişkinin ispatı değildir” formülü olsun:
$$ P(n) \; = \; \forall q \le n \; \neg \mathrm{Prf}_{\mathsf{PA}} \bigl( q, \overline{\ulcorner \bot \urcorner} \bigr) . $$ {#eq:onot-good}
Bir program $P(n)$'yi kontrol edebilir ve $\mathrm{Con}_{\mathsf{PA}}$, $\forall n \, P(n)$'ye denktir. $P(n)$ geçerliyse $n$'ye *iyi*, değilse *kötü* deyin. $n$ kötüyse daha büyük bütün sayılar da kötüdür. Yeni $\sqsubset$ sıralaması sayılar iyi oldukça yukarı sayar, kötü olduklarında ise aşağı sayar:
$$ n \sqsubset m \; \leftrightarrow \; \bigl( P(\max(n, m)) \wedge n < m \bigr) \vee \bigl( \neg P(\max(n, m)) \wedge m < n \bigr) . $$ {#eq:onot-strange}

@fig:onot-pathological iki durumu gösterir. $\mathsf{PA}$ tutarlıysa bütün sayılar iyidir ve $\sqsubset$, olağan $<$ sıralamasıdır. $\mathsf{PA}$ tutarlı değilse $k$, bir çelişkinin ispatının en küçük numarası olsun. O zaman $0, \dots, k - 1$ iyi, $k, k + 1, \dots$ kötüdür. İki iyi sayı olağan sırasındadır. Kötü bir sayı içeren bir ikilide büyük olan sayı önce gelir. Demek ki sıralama şudur:
$$ \dots \sqsubset k + 2 \sqsubset k + 1 \sqsubset k \sqsubset 0 \sqsubset 1 \sqsubset \dots \sqsubset k - 1 . $$ {#eq:onot-strange-bad}

::: figure fig:onot-pathological {fig=f13-onot-pathological width=0.95}
Tuhaf sıralama. Birinci satır onu $\mathsf{PA}$ tutarlıysa gösterir: sayıların olağan sıralaması. İkinci satır, bir çelişkinin en küçük ispatı $k$ ise gösterir; resimde $k = 4$ alınmıştır. $0$'dan $3$'e kadar olan iyi sayılar sırasını korur, kötü sayılar onların önünde durur ve sola doğru sonsuza kadar azalır.
:::

::: proposition prop:onot-pathological (Tipi $\omega$ olan tuhaf bir sıralama) {lean="none: Mathlib has no arithmetization of proofs"}
$\sqsubset$, @eq:onot-strange içindeki bağıntı olsun.

1. $\sqsubset$ ilkel özyinelemelidir ve $\mathsf{PRA}$ onun bütün sayıların bir doğrusal sıralaması olduğunu ispatlar.
2. $\mathsf{PA}$ tutarlıysa bütün $n$ ve $m$ için $n \sqsubset m$, $n < m$'ye denktir. Demek ki $\sqsubset$, tipi $\omega$ olan bir iyi sıralamadır.
3. $f(x, i) = x + i$ olsun. O zaman $\mathsf{PRA}$ şunu ispatlar:
$$ \forall x \, \exists i \; \neg \bigl( f(x, i + 1) \sqsubset f(x, i) \bigr) \rightarrow \mathrm{Con}_{\mathsf{PA}} . $$ {#eq:onot-strange-descent}
4. $\mathsf{PRA}$, $P$'nin $\sqsubset$ için ilerleyici olduğunu ispatlar. Demek ki $\mathsf{PRA}$ üzerinde, $P$ için $\sqsubset$ boyunca sonlu ötesi tümevarım $\mathrm{Con}_{\mathsf{PA}}$'yı gerektirir.

$\mathsf{PA}$ tutarlıysa $\mathsf{PA}$ ne @eq:onot-strange-descent formülünün sol yanını ne de $P$ için $\sqsubset$ boyunca sonlu ötesi tümevarımı ispatlar.
:::

::: proof

1. $\mathrm{Prf}_{\mathsf{PA}}$ ilkel özyinelemelidir ve $P$'de bir sınırlı niceleyici daha vardır. Bu yüzden $P$ ve $\sqsubset$ ilkel özyinelemelidir. Şimdi $\mathsf{PRA}$ içinde çalışıyoruz. $P(n)$ ve $m \le n$ ise $P(m)$ olur, bu yüzden her kötü sayı her iyi sayıdan büyüktür. $n \sqsubset m$'nin ancak ve ancak şu üç durumdan birinde geçerli olduğunu iddia ediyoruz: ikisi de iyidir ve $n < m$; $n$ kötü, $m$ iyidir; ikisi de kötüdür ve $m < n$. İkisi de iyiyse $\max(n, m)$ de iyidir. En az biri kötüyse en büyükleri kötüdür ve $n \sqsubset m$, $m < n$ demektir. Tam olarak biri kötüyse o, büyük olandır; bu yüzden $m < n$, kötü olanın $n$ olduğu anlamına gelir. Bu, iddiayı ispatlar. Her durumda $n \sqsubset m$, $n = m$ ve $m \sqsubset n$'den tam olarak biri geçerlidir. $n \sqsubset m$ ve $m \sqsubset l$ olsun. $n$ iyiyse $m$ iyidir, o zaman $l$ de iyidir ve $n < m < l$ olur. $n$ kötü ve $l$ iyiyse $n \sqsubset l$ olur. $n$ ve $l$ kötüyse $m$ kötüdür ve $l < m < n$ olur. Demek ki $\sqsubset$ geçişkendir.
2. O zaman her $n$ için $P(n)$ geçerlidir ve @eq:onot-strange, $n < m$'ye indirgenir.
3. $\mathsf{PRA}$ içinde çalışıyor ve $\mathrm{Con}_{\mathsf{PA}}$'nın geçerli olmadığını varsayıyoruz. O zaman bir çelişkinin bir $q$ ispatı vardır. Bütün $q + i$ sayıları kötüdür. Bu yüzden her $i$ için $q + i + 1 \sqsubset q + i$ olur ve sol yan $x = q$ için geçerli değildir.
4. $\mathsf{PRA}$ içinde çalışıyoruz. Bütün $y \sqsubset x$ için $P(y)$'nin geçerli olduğunu varsayalım. $x$ kötü olsaydı $x + 1$ kötü olurdu ve $x + 1 \sqsubset x$ olurdu. Bu, $P(x + 1)$ ile çelişir. Demek ki $P(x)$ geçerlidir. Bu, $P$'nin ilerleyici olduğunu söyler. O zaman $P$ için sonlu ötesi tümevarım bütün $x$ için $P(x)$ verir ve bu $\mathrm{Con}_{\mathsf{PA}}$'dır.

Son iddia için $\mathsf{PA}$'nın iki cümleden birini ispatladığını varsayalım. $\mathsf{PA}$, $\mathsf{PRA}$'yı içerir, bu yüzden madde 3 ya da madde 4 gereğince $\mathrm{Con}_{\mathsf{PA}}$'yı ispatlar. @thm:hilp-second gereğince o zaman tutarlı değildir.
:::

Madde 3'teki $q, q + 1, q + 2, \dots$ dizisi, sayan bir makinenin dizisidir. Olağan sıralamada artar. Bir çelişki varsa tuhaf sıralamada sonsuza kadar azalır. Demek ki “bu saat hiçbir zaman sonsuza kadar geri gitmez” önermesi, ispatlar hakkında bir önermeyi gizler.

## Kodları doğal yapan nedir?

Tuhaf sıralamanın tipi $\omega$'dır ve $\mathsf{PA}$ onun bir iyi sıralama olduğunu ispatlamaz, bunu belirli bir dizi için bile ispatlamaz. Demek ki sıralamanın nasıl verildiğini söylemeden “bir teori $\omega$'nın bir iyi sıralama olduğunu ispatlar” diyemeyiz. “$\mathsf{PA}$'nın tutarlılığı $\varepsilon_0$ uzunluğunda bir tümevarım gerektirir” gibi bir cümle, yalnızca makul bir yolla verilmiş bir sıralama için doğrudur.

Makul olan nedir? $\sqsubset$'nin tanımı $\mathsf{PA}$ içindeki ispatlardan söz eder. Kodların tanımı hiçbir teoriden söz etmez. Kodların başka iyi özellikleri de vardır:

- Karşılaştırma, toplamlar, kuvvet ve temel diziler ilkel özyinelemelidir ve $\mathsf{PRA}$ bunların yasalarını ispatlar (@prop:onot-arithmetization).
- Her kod daha küçük kodlardan, ordinaller için anlamı olan işlemlerle kurulur ve bir kodun değeri onun kuruluşunu izler.
- Bölüm 11'in yaptığı gibi, daha büyük ordinaller için semboller eklenebilir ve eski kodların karşılaştırılması aynı kalır.

Bu bir betimlemedir, bir tanım değildir. Kreisel 1968'de sayıların hangi iyi sıralamalarının doğal olduğunu tartıştı [@kreisel1968]. Rathjen'in bir derleme makalesi bu soruyu yukarıdaki gibi örneklerle yeniden ele alır [@rathjen1999]. Hiçbir tanım üzerinde genel bir uzlaşma sağlanmamıştır. Bu yüzden bu kitabın hiçbir teoremi “tipi $\varepsilon_0$ olan her doğal sıralama için” demez. Teoremler @def:onot-code içindeki kodlardan söz eder.

::: pitfall pit:onot-type (Tip, ilkenin kendisi değildir)
“$T$, $\alpha$'ya kadar sonlu ötesi tümevarımı ispatlar” sözü, sabit bir kod sistemindeki bir $\alpha$ kodu hakkında bir önermedir. Bir ordinal hakkında bir önerme değildir. Aynı tipteki iki sıralama gerçekte izomorf olabilir, ama $T$ onların izomorf olduğunu ispatlamayabilir. Tuhaf sıralama ile olağan sıralama için, izomorfizmanın $\mathsf{PA}$ içindeki bir ispatı $\mathrm{Con}_{\mathsf{PA}}$'nın bir ispatını verirdi.
:::

::: check chk:onot-pathological

1. Bir çelişkinin en küçük ispatının $4$ olduğunu varsayın. $0, 1, \dots, 7$ sayılarını $\sqsubset$'ye göre sıralayın.
2. $\mathsf{PRA}$, iki durumdan hangisinin geçerli olduğunu bilmediği hâlde neden $\sqsubset$'nin bir doğrusal sıralama olduğunu ispatlar?
3. Kuruluşta $\mathsf{PA}$ yerine $\mathsf{ZFC}$ kümeler teorisini koyun. Yeni sıralama için iniş ilkesi neyi gerektirir ve bu sıralamanın tipi nedir?
:::
