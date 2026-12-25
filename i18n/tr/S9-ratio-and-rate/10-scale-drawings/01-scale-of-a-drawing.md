---
title: Bir çizimin ölçeği
source: content/S9-ratio-and-rate/10-scale-drawings/01-scale-of-a-drawing.md
source_hash: "4b21f9e7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir telefondaki kedi fotoğrafı küçüktür ama fotoğraftaki kedi gerçek kediyle aynı biçimdedir. Fotoğraftaki her uzunluk, gerçek uzunluğun aynı sayıya bölünmesiyle bulunur. Böyle yapılmış bir çizimin bir adı vardır.

## Ölçekli çizimler ve ölçekler

::: definition def:scl-drawing (Ölçekli çizim) {lean="none: the name of a kind of picture; the propositions of this chapter state the facts about the lengths"}
**Ölçekli çizim**, bir nesnenin her uzunluğunu, gerçek uzunluğun aynı sayıyla çarpımı olarak gösteren çizimidir. Haritalar ve oda planları ölçekli çizimlerdir. Gemi maketleri de aynı biçimde, belli bir ölçekle yapılır.
:::

::: definition def:scl-scale (Ölçek) {lean="none: school name for the ratio of two lengths; the propositions state the facts"}
Ölçekli bir çizimde, çizimdeki bir uzunluğun gerçek uzunluğa oranına **ölçek** denir. İki uzunluk da aynı birimle alınır. Ölçek çoğu zaman $1 : n$ diye yazılır: gerçek dünyadaki $n$ birim için çizimde 1 birim.
:::

Mai'nin planının ölçeği $1 : 50$'dir. İki uzunluğun birimi aynı olduğu için ölçeğin birimi yoktur. Plandaki 1 cm odada 50 cm'dir, plandaki 1 mm odada 50 mm'dir ve plandaki 1 m gerçekte 50 m olurdu. Ölçek, iki birimle sözcüklerle de söylenebilir: “1 cm için 50 cm” ya da “2 cm için 1 m”. Bunu oran olarak yazmak için önce birimleri aynı yapın.

::: example ex:scl-words-to-ratio (Sözcüklerden orana)
Bir plan “1 cm için 2 m” diyor. Ölçeği oran olarak yazın.

2 m, 200 cm'dir. Yani plandaki 1 cm gerçek dünyada 200 cm'dir ve ölçek $1 : 200$'dür.
:::

::: example ex:scl-ratio-to-words (Orandan sözcüklere)
Bir haritanın ölçeği $1 : 25\,000$'dir. Haritadaki 1 cm, yerde hangi uzunluğa karşılık gelir?

Haritadaki 1 cm yerde $25\,000$ cm'dir. $25\,000$ cm, 250 m'dir. Yani haritadaki 1 cm yerde 250 m'dir.
:::

## Çizimden gerçeğe

Çizimin her uzunluğu, gerçek uzunlukla aynı $1 : n$ oranındadır. Bu yüzden gerçek uzunluklar, çizimdeki uzunluklarla orantılıdır ve orantı sabiti $n$'dir. @fig:scl-lines Mai'nin planını bir çift sayı doğrusu üzerinde gösteriyor.

::: figure fig:scl-lines {fig=s9-scl-lines width=1}
$1 : 50$ ölçeği bir çift sayı doğrusu üzerinde. Üstteki doğru plandaki uzunluğu santimetre cinsinden, alttaki doğru gerçek uzunluğu santimetre cinsinden gösterir. 1 cm'nin altında 50 cm, 4 cm'nin altında 200 cm, 8 cm'nin altında 400 cm vardır.
:::

::: proposition prop:scl-lengths (Ölçekte uzunluklar)
Bir ölçekli çizimin ölçeği $1 : n$ olsun. Çizimdeki bir $d$ uzunluğu ile onun gösterdiği gerçek $r$ uzunluğu aynı birimdeyse $r = n \times d$ ve $d = r \div n$ olur.
:::

::: proof
Ölçeğin tanımına göre $d : r$ oranı $1 : n$ oranına denktir. @prop:eqr-values gereği değerleri eşittir: $\tfrac{r}{d} = \tfrac{n}{1} = n$. Her iki tarafı $d$ ile çarpın: $r = n \times d$. Bunun her iki tarafını $n$'ye bölün: $d = r \div n$.
:::

Demek ki “$n$ ile çarpın” çizimden gerçek dünyaya götürür, “$n$'ye bölün” geri getirir. Cevap, başladığınız uzunluğun biriminde çıkar. Onu büyüklüğe uyan bir birime çevirin: oda için metre, yol için kilometre.

::: example ex:scl-table (Plandaki masa)
Mai'nin masası $1 : 50$ ölçekli planında 2.4 cm uzunluğunda. Gerçek masanın uzunluğu nedir? Yazı masasının uzunluğu 90 cm. Planda kaç cm'dir?

Gerçek masa $50 \times 2.4 = 120$ cm, yani 1.2 m'dir. Planda yazı masası $90 \div 50 = 1.8$ cm'dir.
:::

::: example ex:scl-find-scale (Ölçeği bulun)
Bir duvar 6 m uzunluğunda. Bir planda 12 cm uzunluğunda. Planın ölçeği nedir?

6 m, 600 cm'dir. Ölçek $12 : 600$'dür. İki terimi de 12'ye bölün: $1 : 50$.
:::

::: pitfall pit:scl-mixed-units (Ölçekte aynı birimler)
6 m'lik bir duvar planda 12 cm. Leo ölçeği $12 : 6$ diye yazıyor, bu da $2 : 1$ eder. Bu, planın duvarın iki katı büyüklükte olduğunu söyler. Bir uzunluk için santimetre, öbürü için metre kullandı. Önce ikisini de santimetreye çevirin: $12 : 600$, yani $1 : 50$.
:::

::: check chk:scl-scale
1. Bir planın ölçeği “1 cm için 5 m”. Bunu $1 : n$ oranı olarak yazın.
2. Bir planın ölçeği $1 : 200$. Bir oda planda 3.5 cm uzunluğunda. Gerçek odanın uzunluğu kaç metredir?
3. 15 m uzunluğundaki bir bahçe bir çizimde 30 cm uzunluğunda. Çizimin ölçeği nedir?
:::
