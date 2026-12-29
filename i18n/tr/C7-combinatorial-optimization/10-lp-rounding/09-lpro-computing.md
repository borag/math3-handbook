---
title: "Hesaplama"
source: content/C7-combinatorial-optimization/10-lp-rounding/09-lpro-computing.md
source_hash: "e9503d40"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir teorem en kötü durumdan söz eder. Sıradan bir günde ne olur? Bu bölümün her algoritması kendi çalışması için bir sınır verir, dolayısıyla bunu optimumu bilmeden ölçebiliriz.

## İspatıyla birlikte bir orman

`SteinerForest` fonksiyonu satın alınan ayrıtları, tutulan ayrıtları ve bütün hendekleri kesin kesirlerle döndürür. Sonucun bir testi programa güvenmeyi gerektirmez. Tutulan ayrıtların bütün ikilileri bağladığını kontrol edin, her ayrıtı kesen hendekleri toplayıp maliyetiyle karşılaştırın ve ormanın maliyetini bütün hendeklerin toplamına bölün.

Bir karede $n$ rastgele nokta, ayrıtlar olarak bütün nokta çiftlerini ve bağlanması gereken $\frac n4$ rastgele ikili aldık. Demek ki $k = \frac n2$ terminal vardır. Tablo, her büyüklükten 20 örnek için maliyetin dual değere oranını verir.

| $n$ | $k$ | $2 - \frac2k$ | Satın alınan bütün ayrıtlar, ortalama | Tutulan ayrıtlar, ortalama | Tutulan ayrıtlar, en büyük |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 8 | 4 | 1.500 | 1.672 | 1.268 | 1.449 |
| 16 | 8 | 1.750 | 2.167 | 1.566 | 1.680 |
| 32 | 16 | 1.875 | 2.454 | 1.755 | 1.819 |
| 64 | 32 | 1.938 | 2.814 | 1.858 | 1.895 |

Son adım önemlidir: o olmadan oran 2'nin üzerine çıkar. Onunla da oran hâlâ teoremin sınırına yakındır. Bu, ormanların kötü olduğu anlamına gelmez: oran, optimumla değil, dual değerle karşılaştırır.

Küme örtüsü için, $n$ eleman üzerinde $2n$ rastgele kümeden oluşan aileler aldık. Her eleman bir kümede $\frac14$ olasılıkla bulunur, maliyetler 1 ile 10 arasındadır ve her elemanın ayrıca maliyeti 10 olan kendi kümesi vardır. Sayılar 30 aile üzerinden ortalamalardır.

| $n$ | Açgözlünün $L$'ye oranı | Yuvarlamanın $L$'ye oranı |
| ---: | ---: | ---: |
| 5 | 1.065 | 1.000 |
| 10 | 1.100 | 1.029 |
| 20 | 1.160 | 1.682 |

Küçük aileler için programın sık sık tam sayılı bir çözümü vardır ve o zaman yuvarlama kusursuzdur. Daha büyük aileler için $f$ ve onunla birlikte $\frac1f$ eşiğini geçen kümelerin sayısı büyür. Açgözlü algoritma ortalama olarak sınırın en çok $\%16$ üzerinde, $H_k$'nin çok altında kalır.

## Bilinen en iyi oranlar

Ne kadar ileri gidilebilir? Her problem için iki soru vardır: polinom zamanlı bir algoritmanın en iyi oranı ve bir varsayım altında polinom zamanlı hiçbir algoritmanın altına inemeyeceği bir sınır. Tabloda yalnızca hakem incelemesinden geçmiş sonuçlar vardır. Büyük örneklerde 0'a giden kazançları dışarıda bırakıyoruz.

| Problem | Oran | Sınır | Varsayım |
| --- | --- | --- | --- |
| Köşe örtüsü | 2 (@thm:lpro-half-integral) | $\sqrt2 - \varepsilon$ [@khotminzersafra2023] | P $\neq$ NP |
| Küme örtüsü, $n$ eleman | $H_k$ (@thm:lpro-greedy-set-cover) | $(1 - \varepsilon) \ln n$ [@dinursteurer2014] | P $\neq$ NP |
| 3 literalli tümceler | $\frac78$ (@exr:lpro-three-literals) | $\frac78 + \varepsilon$ [@hastad2001] | P $\neq$ NP |
| Steiner ağacı | $\ln 4 + \varepsilon < 1.39$ [@byrka2013] | $\frac{96}{95}$ [@chlebikchlebikova2008] | P $\neq$ NP |
| Steiner ormanı | $2 - 10^{-11}$ [@ahmadi2025] | ağaç için olan | P $\neq$ NP |
| Tesis yeri seçimi, metrik | 1.488 [@li2013] | 1.463 [@guhakhuller1999] | P $\neq$ NP'den güçlü |
| Makinelerdeki işler | 2 (@thm:lpro-scheduling) | $\frac32$ [@lenstrashmoystardos1990] | P $\neq$ NP |

$\frac78 + \varepsilon$ sınırı, tam olarak üç literalli tümceler içindir. Orada daha büyük bir oran daha iyidir ve polinom zamanlı hiçbir algoritma sınıra ulaşmaz. Tabloda $\varepsilon$ herhangi bir pozitif sayıdır. Köşe örtüsü için eski sınır 1.36'ydı [@dinursafra2005]. Tek çözümlü oyunlar sanısı altında köşe örtüsünün hiçbir $2 - \varepsilon$ oranı yoktur [@khotregev2008]. Tesis yeri seçimi için varsayım, NP'de $n^{O(\log \log n)}$ adımda çözülemeyen problemler bulunduğudur. D14 cildi böyle sınırları açıklar.

Üç iddia, bu bölüm yazılmadan önceki son haftalardandır. Onlara 27 Aralık 2026'da yeniden baktık. Hakem incelemesinden geçmemiş ön baskılardı ve bu bölümde hiçbir şey onları kullanmaz. 14 Aralık 2026 tarihli bir metin, Steiner ağacı için $\ln 4$'ün biraz altında bir oran iddia eder [@hajiaghayi2026]. 17 Aralık tarihli bir başkası aynı problem için 1.288 iddia eder [@lizeng2026]. 25 Kasım tarihli bir metin, tesis yeri seçimi için, tablodaki 1.463 sınırına inen bir oran iddia eder [@hajiaghayimahdian2026].

::: check chk:lpro-computing
1. İlk tabloda, satın alınan bütün ayrıtların ortalaması teoremle çelişmeden neden $2 - \frac2k$'den büyük olabilir?
2. Bir çalışma, maliyeti 540 olan bir orman ve toplamı 300 olan hendekler döndürüyor. Optimum hakkında ne bilirsiniz?
3. Steiner ormanının satırındaki sınır neden en az Steiner ağacınınki kadardır?
:::
