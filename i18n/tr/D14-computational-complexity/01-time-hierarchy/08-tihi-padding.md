---
title: Dolgu ve bilinmeyenler
source: content/D14-computational-complexity/01-time-hierarchy/08-tihi-padding.md
source_hash: "baf52c56"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Daha uzun kelimeler

Bir makinenin zamanı, girdisinin uzunluğuna göre ölçülür. Bunu [[padding-argument|**dolgu argümanı**]] (padding argument) kullanır. Bir kümenin her kelimesinden sonra o kadar çok ek sembol yazın ki küme için yavaş olan bir makine yeni uzunluğa göre hızlı olsun. O zaman küçük zaman sınırları üzerine bir önerme, büyük zaman sınırları üzerine bir önerme verir.

::: proposition prop:tihi-padding (Eşitlikler yukarı taşınır) {lean="none: Mathlib has no time classes"}
1. $\mathrm{P} = \mathrm{NP}$ ise $\mathrm{EXP} = \mathrm{NEXP}$ olur.
2. $\mathrm{DTIME}(n^2) = \mathrm{NTIME}(n^2)$ ise, $\mathrm{DTIME}(T) = \mathrm{NTIME}(T)$ eşitliği, bütün $n$ için $T(n) \geq n^2$ olan zaman kurulabilir her $T$ için geçerlidir.
:::

::: proof
Her iki maddede de kapsamalardan biri açıktır.

1. $N$, $A$'ya $c \, 2^{n^k}$ zamanda karar versin; burada $k \geq 1$ olsun. Dolgulu $A'$ kümesi, $x \in A$ ve $s = 2^{|x|^k}$ olmak üzere $x \, 0 \, 1^s$ kelimelerinden oluşur. Nondeterministik bir makine $A'$'ya polinom zamanda şöyle karar verir. Girdisinin son $0$'ını ve ondan önceki $x$ kelimesini bulur, ondan sonraki birleri de ikilik tabanda sayar. $|x|^k$ değerini hesaplar ve $\operatorname{bin}(s)$'nin, $\operatorname{bin}(s)$'nin sonuna kadar, bir $1$ ve ardından $|x|^k$ sıfırdan oluşup oluşmadığını test eder. $s$ yanlışsa reddeder. Değilse $N$'yi $x$ üzerinde çalıştırır ve bu en çok $c \, 2^{|x|^k} = c \, s$ adım alır. Demek ki $A' \in \mathrm{NP}$ ve varsayım gereği $A' \in \mathrm{P}$ olur.

Şimdi $A$'ya tahmin kullanmadan karar verelim. Uzunluğu $n$ olan $x$ üzerinde, $s = 2^{n^k}$ olmak üzere $x \, 0 \, 1^s$ kelimesini yazın. Bu kelimenin uzunluğu $m = n + 1 + 2^{n^k} \leq 2^{n^k + n + 1}$ olur. $A'$ için bir makine bu kelime üzerinde en çok $c' m^d \leq c' \, 2^{d(n^k + n + 1)}$ adım atar, dolayısıyla $A \in \mathrm{EXP}$ olur.

2. $N$, $A$'ya $c \, T$ zamanda karar versin. $g(n) = \lceil \sqrt{T(n)} \, \rceil$ olsun ve $A'$, $x \in A$ ve $s = g(|x|)$ olmak üzere $x \, 0 \, 1^s$ kelimelerinden oluşsun. Makine $\operatorname{bin}(T(n))$'den $\operatorname{bin}(g(n))$'yi basamak basamak, $\log T(n)$'ye göre polinom olan bir zamanda bulur. Demek ki $g(n)$'yi $O(T(n))$ adımda hesaplar.

$A' \in \mathrm{NTIME}(m^2)$ olduğunu gösterelim. Uzunluğu $m$ olan bir girdi üzerinde son $0$'ı, ondan önceki $x$ kelimesini ve ondan sonraki birlerin sayısı olan $s$'yi $O(m)$ adımda bulun. Sonra $g(|x|)$'i $c'' m^2$ adımlık bir saat altında hesaplayın; burada $c''$ o kadar büyüktür ki bu hesaplama en çok $c'' \, T(|x|)$ adım alır. Saatin süresi dolarsa ya da $g(|x|) \neq s$ ise reddedin. Değilse $N$'yi $x$ üzerinde çalıştırın. $s = g(|x|)$ ise $T(|x|) \leq s^2 \leq m^2$ olur. Demek ki doğru bir kelime için saatin süresi dolmaz ve $N$'nin çalışması en çok $c \, m^2$ adım alır.

Varsayım gereği deterministik bir makine $A'$'ya $O(m^2)$ adımda karar verir. $A$'ya karar vermek için $x \, 0 \, 1^{g(n)}$ kelimesini $O(T(n))$ adımda yazın ve bu makineyi çalıştırın. $T(n) \geq n^2$ ve $T(n) \geq 1$ olduğundan $n \leq g(n)$ ve $1 \leq g(n) \leq 2\sqrt{T(n)}$ olur. Demek ki $m = n + 1 + g(n) \leq 3 \, g(n) \leq 6 \sqrt{T(n)}$ olur ve çalışma $O(m^2) = O(T(n))$ adım alır. Dolayısıyla $A \in \mathrm{DTIME}(T)$ olur.
:::

Madde 2, $T$'nin kurulabilir olduğunu iki kez kullanır: dolgulu bir kelimenin test edilmesi için ve böyle bir kelimenin yazılması için.

::: example ex:tihi-padding ($\mathrm{NTIME}(2^n)$ içinde bir küme)
Bir $N$ makinesi, $n \geq 2$ için, $A$'ya $2^n$ zamanda karar versin. $10$ harfli bir $x$ kelimesi için dolgulu kelime, $1035$ harfli $x \, 0 \, 1^{1024}$ kelimesidir. $N$, $x$ üzerinde en çok $1024$ adım atar, dolayısıyla zamanı dolgulu uzunluğa göre doğrusaldır. $A'$ için $m^3$ adım atan deterministik bir makine, $A$ için $x$ üzerinde yaklaşık $1035^3 \approx 1.1 \cdot 10^9$ adım, genel olarak da yaklaşık $8^n$ adım atan bir makine verir.
:::

Demek ki $\mathrm{EXP} \neq \mathrm{NEXP}$ ise $\mathrm{P} \neq \mathrm{NP}$ olur: farklar aşağı taşınır. İspat öbür yönde işlemez, çünkü bir kelime kısaltılamaz. Bölüm 2, büyük sınırlar için bir eşitliğin $\mathrm{NP}$ içindeki az kelimeli kümeler hakkında ne söylediğini bulur.

Madde 2, $1$ üssünden değil $2$ üssünden başlar, çünkü bu bölümün makineleri için $\mathrm{DTIME}(n) \neq \mathrm{NTIME}(n)$ olur. Bunu 1983'te W. J. Paul, N. Pippenger, E. Szemerédi ve W. T. Trotter ispatladı [@paul1983]. Burada ispatlamıyoruz. Yöntemleri $n^2$'ye taşınmaz.

## Şimdiye kadarki sınıflar

@fig:tihi-classes elimizde ne olduğunu gösteriyor.

::: figure fig:tihi-classes {fig=d14-tihi-classes width=0.95}
Bu bölümün sınıfları. Bir sınıftan yukarıdaki bir başka sınıfa giden çizgi, alttaki sınıfın üsttekinin içinde olduğunu belirtir. Kalın çizgiler, kesin olduğu bilinen kapsamalardır. İnce çizgiler için bunu bilmiyoruz. Kesikli yaylar da kesin kapsamaları gösterir; her biri iki adımı kapsar.
:::

Hiyerarşi teoremleri, aynı türden olup sınırları farklı olan sınıfları ayırır. 1983 teoremi, iki makine türünü aynı sınırda ayırır. 24 Aralık 2026'da aşağıdakilerin hepsi çözülmemişti:

- $\mathrm{P} = \mathrm{NP}$ midir?
- $\mathrm{NP} = \mathrm{EXP}$ midir?
- $\mathrm{EXP} = \mathrm{NEXP}$ midir?

$\mathrm{P} \subseteq \mathrm{NP} \subseteq \mathrm{EXP}$ ve $\mathrm{P} \neq \mathrm{EXP}$ olduğundan, ilk iki cevaptan en az biri hayırdır. $\mathrm{NP} \neq \mathrm{NEXP}$ olduğundan, ikinci ve üçüncü cevabın ikisi birden evet olamaz. $\mathrm{NP} \neq \mathrm{E}$ olduğunu ispatlamak kolaydır, ama 24 Aralık 2026'da bu iki sınıftan birinin diğerini içerip içermediği çözülmemişti (@exr:tihi-np-e).

::: check chk:tihi-padding
1. Bir $A$ kümesi $\mathrm{NTIME}(n^6)$ içindedir. Madde 2'nin ispatı, $T(n) = n^6$ için, uzunluğu $10$ olan bir kelimeye kaç tane bir ekler?
2. $\mathrm{P} = \mathrm{NP}$ olduğunu varsayın. $\mathrm{NP} \neq \mathrm{EXP}$ olduğunu gösterin.
3. $\mathrm{EXP} = \mathrm{NEXP}$ eşitliğinin $\mathrm{P} = \mathrm{NP}$ verdiğini neden aynı yolla ispatlayamayız?
:::
