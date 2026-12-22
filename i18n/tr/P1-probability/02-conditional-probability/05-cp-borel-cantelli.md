---
title: Borel ve Cantelli lemmaları
source: content/P1-probability/02-conditional-probability/05-cp-borel-cantelli.md
source_hash: "6aa91d29"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sonsuz sayıda atışlı iki oyun düşünün. Birinci oyunda $n$'inci atışta, tura gelme olasılığı $1/n^2$ olan bir madenî para kullanılır. İkinci oyunda $n$'inci atışta, bu olasılığı $1/n$ olan bir para kullanılır. Atışlar bağımsızdır. İki oyunda da tura gelme olasılığı $0$'a yakınsar. Turalar bir süre sonra durur mu, yoksa sonsuza kadar gelmeye devam eder mi?

@fig:cp-borel-cantelli her oyunun yirmi oynanışını 200'üncü atışa kadar gösteriyor. Birinci oyunda turalar erken gelir, sonra durur. İkinci oyunda seyrekleşir ama durmaz. Bu kısmın iki lemması, bunun 1 olasılıkla gerçekleştiğini ispatlar. Fark, yakınsayan $\sum 1/n^2$ serisinde ve ıraksayan $\sum 1/n$ serisindedir (N1, Bölüm 4).

::: figure fig:cp-borel-cantelli {fig=p1-borel-cantelli width=1}
Her oyunun yirmi oynanışı, her satırda bir oynanış. İlk 200 atıştaki her tura için bir nokta konmuştur. (a) $\mathbb{P}(n \text{'inci atışta tura}) = 1/n^2$: olasılıkların toplamı sonludur ve her oynanışta turalar birkaç atış sonra durur. (b) $\mathbb{P}(n \text{'inci atışta tura}) = 1/n$: toplam sonsuzdur ve turalar gelmeye devam eder.
:::

## Sonsuz kez {#sec:cp-infinitely-often}

$A_1, A_2, \dots$ olaylar olsun. “$A_n$'lerden sonsuz tanesi gerçekleşir” olayını istiyoruz. Bir $\omega$ sonucu ancak ve ancak her $m$ için $n \ge m$ olan bir $A_n$ içinde bulunuyorsa sonsuz çoklukta $A_n$ içindedir: $\omega \in A_n$ olan son bir $n$ yoktur. Bu, sözleri birleşim ve kesişimlere çevirir.

::: definition def:limsup-events (Olayların üst limiti)
$A_1, A_2, \dots$ olaylar olsun. $A_n$ olaylarından kurulan şu kümeye **olayların üst limiti** (limit superior of events) denir:
$$\limsup_{n \to \infty} A_n = \bigcap_{m=1}^{\infty} \bigcup_{n=m}^{\infty} A_n.$$
:::

::: lean def:limsup-events
:::

::: proposition prop:cp-limsup-infinitely-often (Üst limit “sonsuz kez”dir)
Bir $\omega$ sonucu ancak ve ancak sonsuz çoklukta $n$ için $\omega \in A_n$ ise $\limsup_n A_n$ içindedir. Bu yüzden $\limsup_n A_n$ kümesini “$A_n$ sonsuz kez” diye okuruz.
:::

::: proof
$\omega$ sonsuz çoklukta $n$ için $A_n$ içindeyse, her $m$ için bu $n$'lerden biri $m$'den büyük ya da eşittir. Bu yüzden her $m$ için $\omega \in \bigcup_{n \ge m} A_n$ olur ve $\omega$ kesişimdedir. $\omega$ yalnızca sonlu çoklukta $n$ için $A_n$ içindeyse, $N$ bunların hepsinden büyük bir sayı olsun. O zaman $\omega \notin \bigcup_{n \ge N} A_n$ olur, dolayısıyla $\omega$ kesişimde değildir.
:::

::: lean prop:cp-limsup-infinitely-often
:::

$\limsup A_n$ kümesi bir olaydır, çünkü bir $\sigma$-cebir sayılabilir birleşimler ve sayılabilir kesişimler altında kapalıdır. $U_m = \bigcup_{n \ge m} A_n$ birleşimleri $m$ büyüdükçe küçülür ve kesişimleri $\limsup A_n$ olur. Bu yüzden olasılığın yukarıdan sürekliliği (Bölüm 1) şunu verir:
$$\mathbb{P}\big(\limsup_{n \to \infty} A_n\big) = \lim_{m \to \infty} \mathbb{P}(U_m).$$
$\limsup A_n$ olayının tümleyeni, yalnızca sonlu çoklukta $A_n$ olayının gerçekleştiği olaydır: $\bigcup_{m} \bigcap_{n \ge m} A_n^c$, yani “bir $m$'den itibaren hiçbir $A_n$ gerçekleşmez”.

## Birinci lemma {#sec:cp-first-lemma}

::: theorem thm:borel-cantelli-first (Borel ve Cantelli'nin birinci lemması)
$A_1, A_2, \dots$ olaylar olsun ve $\sum_{n=1}^{\infty} \mathbb{P}(A_n) < \infty$ olsun. O zaman $\mathbb{P}(\limsup_n A_n) = 0$ olur: 1 olasılıkla $A_n$ olaylarından yalnızca sonlu tanesi gerçekleşir.
:::

::: proof
Her $m$ için $\limsup_n A_n$ olayı $U_m = \bigcup_{n \ge m} A_n$ içindedir. Monotonluk ve sayılabilir çoklukta olay için birleşim sınırı (Bölüm 1) şunu verir:
$$\mathbb{P}\big(\limsup_n A_n\big) \le \mathbb{P}(U_m) \le \sum_{n=m}^{\infty} \mathbb{P}(A_n).$$
Sağ taraf yakınsak bir serinin kuyruğudur, bu yüzden $m \to \infty$ iken $0$'a yakınsar (N1, Bölüm 4). Sol taraf $m$'ye bağlı değildir, bu yüzden $0$'dır.
:::

::: lean thm:borel-cantelli-first
:::

Birinci lemma bağımsızlık gerektirmez. Birinci oyunda $\sum 1/n^2 = \pi^2/6$ sonludur, bu yüzden 1 olasılıkla yalnızca sonlu sayıda tura gelir.

::: example ex:cp-long-runs (Uzun tura serileri)
Hilesiz bir madenî parayı sonsuza kadar atın. $A_n$, “$n, n+1, \dots, 2n-1$ numaralı $n$ atışın hepsi turadır” olayı olsun. O zaman $\mathbb{P}(A_n) = 2^{-n}$ ve $\sum 2^{-n} = 1$ olur. Birinci lemmaya göre 1 olasılıkla $A_n$'lerden yalnızca sonlu tanesi gerçekleşir. Atış aralıkları üst üste biner, bu yüzden olaylar bağımsız değildir ve lemma bunların bağımsız olmasını gerektirmez.
:::

## İkinci lemma {#sec:cp-second-lemma}

Birinci lemmanın karşıtı bağımsızlık olmadan geçersizdir. $\mathbb{P}(A) = 1/2$ olan tek bir $A$ olayı alın ve her $n$ için $A_n = A$ yazın. O zaman $\sum \mathbb{P}(A_n) = \infty$ olur, ama $\limsup A_n = A$ olayının olasılığı $1$ değil, $1/2$'dir. Bağımsızlık varsa karşıtı da geçerlidir. İspatta şu eşitsizliği kullanırız:
$$1 - x \le e^{-x} \quad \text{her gerçek sayı için: } x.$$
Bunu ispatlamak için $g(x) = e^{-x} - 1 + x$ olsun. O zaman $g(0) = 0$ ve $g'(x) = 1 - e^{-x}$ olur. Bu türev $x < 0$ için negatif, $x > 0$ için pozitiftir. Böylece $g$, $x = 0$'daki $0$ değerine kadar düşer ve ondan sonra yükselir, dolayısıyla her $x$ için $g(x) \ge 0$ olur.

::: theorem thm:borel-cantelli-second (Borel ve Cantelli'nin ikinci lemması)
$A_1, A_2, \dots$ karşılıklı bağımsız olaylar olsun ve $\sum_{n=1}^{\infty} \mathbb{P}(A_n) = \infty$ olsun. O zaman $\mathbb{P}(\limsup_n A_n) = 1$ olur: 1 olasılıkla $A_n$ olaylarından sonsuz tanesi gerçekleşir.
:::

::: proof
$\bigcup_{m} \bigcap_{n \ge m} A_n^c$ tümleyeninin olasılığının $0$ olduğunu göstereceğiz. Birleşim sınırı sayesinde, her $m$ için $\mathbb{P}\big(\bigcap_{n \ge m} A_n^c\big) = 0$ olduğunu göstermek yeter.

$m$'yi sabitleyin ve $N \ge m$ alın. @prop:cp-independent-complements gereğince $A_n^c$ olayları karşılıklı bağımsızdır, bu yüzden şu eşitsizlik sağlanır:
$$\mathbb{P}\Big(\bigcap_{n=m}^{N} A_n^c\Big) = \prod_{n=m}^{N} \big(1 - \mathbb{P}(A_n)\big) \le \prod_{n=m}^{N} e^{-\mathbb{P}(A_n)} = \exp\Big(-\sum_{n=m}^{N} \mathbb{P}(A_n)\Big).$$
Seri ıraksar, bu yüzden $m$'den $N$'ye kısmi toplamları $N \to \infty$ iken sonsuza ıraksar ve sağ taraf $0$'a yakınsar. $\bigcap_{n=m}^{N} A_n^c$ olayları $N$ büyüdükçe küçülür ve kesişimleri $\bigcap_{n \ge m} A_n^c$ olur. Olasılığın yukarıdan sürekliliğine göre $\mathbb{P}\big(\bigcap_{n \ge m} A_n^c\big) = \lim_{N} \mathbb{P}\big(\bigcap_{n=m}^{N} A_n^c\big) = 0$ olur.
:::

::: lean thm:borel-cantelli-second
:::

İkinci oyunda atışlar bağımsızdır ve $\sum 1/n = \infty$ olur, bu yüzden 1 olasılıkla sonsuz sayıda tura gelir. İki lemma birlikte bağımsız olaylar için keskin bir kural verir: $\sum \mathbb{P}(A_n)$ sonluysa sonsuz tanesinun gerçekleşme olasılığı $0$, sonsuzsa $1$'dir.

::: example ex:cp-monkey (Klavyedeki maymun)
Bir maymun 26 tuşlu bir klavyede sonsuza kadar yazı yazıyor. Her tuş vuruşu, diğer vuruşlardan bağımsız olarak her tuşa $1/26$ olasılıkla denk gelir. MATH kelimesi metinde görünür mü ve kaç kez?

Metni dört harflik bloklara bölün: 1 ile 4 arası harfler, 5 ile 8 arası harfler, ve böyle devam eder. $A_k$, “$k$ numaralı blok MATH yazar” olayı olsun. Bloklar ayrık tuş vuruşları kümeleri kullanır, bu yüzden $A_k$ olayları karşılıklı bağımsızdır (bunu @exr:cp-blocks alıştırmasında ispatlıyoruz) ve her $k$ için $\mathbb{P}(A_k) = 26^{-4} = 1/456\,976$ olur. Bu eşit pozitif sayıların toplamı sonsuzdur. İkinci lemmaya göre 1 olasılıkla MATH kelimesi sonsuz sayıda bloğu doldurur. @fig:cp-infinite-monkey bloklara bölünüşü gösteriyor. Kelime iki bloğa yayılarak da görünebilir. Bu ek yerler sayıyı yalnızca artırır.
:::

::: figure fig:cp-infinite-monkey {fig=p1-infinite-monkey width=1}
Dört harflik bloklara bölünmüş rastgele bir metin. “$k$ numaralı blok MATH yazar” olayları ayrık harfler kullanır, bu yüzden bağımsızdır ve her birinin olasılığı $26^{-4}$'tür. Olasılıklarının toplamı sonsuzdur ve ikinci lemma MATH kelimesinin sonsuz sayıda bloğu doldurduğunu söyler.
:::

Aynı yöntem, tuş vuruşları bağımsız olduğu ve her tuşun olasılığı pozitif olduğu sürece, bir kitabın metni gibi her sonlu kelime için çalışır. Bekleme uzundur. MATH için yaklaşık $26^4$, yani yarım milyona yakın harf gerekir. Bir kitap için süre, evrenin yaşından çok daha uzundur. Ama 1 olasılıkla kelime gelir ve yine gelir.

::: pitfall
İkinci lemma bağımsızlık ister. Sık yapılan hata, onu bağımsız olmayan olaylara uygulamaktır. Örneğin $[0, 1]$ aralığında tek bir düzgün $U$ noktası için $A_n = \{U < 1/n\}$ olayları böyledir. Burada $\sum \mathbb{P}(A_n) = \sum 1/n = \infty$ olur, ama $U > 0$ olan bir sonuç yalnızca sonlu çoklukta $A_n$ içindedir ve $\mathbb{P}(U = 0) = 0$ olur. Bu yüzden $\mathbb{P}(\limsup A_n) = 0$ olur.
:::

::: check chk:cp-borel-cantelli
1. Bağımsız olayların $\mathbb{P}(A_n) = 1/n^{3/2}$ olsun. Bunların sonsuz tanesi gerçekleşir mi?
2. Bağımsız olayların $\mathbb{P}(A_n) = 1/\sqrt{n}$ olsun. Bunların sonsuz tanesi gerçekleşir mi? Olaylar bağımsız değilse ne olur?
3. “$A_n$'lerin sonlu tanesi dışında hepsi gerçekleşir” olayını birleşim ve kesişimlerle yazın.
:::
