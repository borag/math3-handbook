---
title: Artan zincir koşulu
source: content/A4-rings/11-noetherian-rings/01-noeth-acc.md
source_hash: "6e5e9d2e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu bölümde halkalar değişmeli ve $1$ elemanlıdır. Modül, Bölüm 8'deki gibi, böyle bir halka üzerinde bir modüldür.

## Üç koşul

$M$ bir $R$-modülü olsun. Alt modüllerin bir *artan zinciri*, $M$'nin alt modüllerinden oluşan $N_1 \subseteq N_2 \subseteq N_3 \subseteq \cdots$ dizisidir. Her $m \geq n$ için $N_m = N_n$ olacak şekilde bir $n$ varsa zincir *durur*. $R$ halkası kendi üzerinde bir modül olarak alındığında alt modüller ideallerdir. Bu yüzden $R$'nin alt modüllerinin bir artan zinciri, $R$'nin ideallerinin bir artan zinciridir.

::: definition def:noeth-acc (Artan zincir koşulu)
$M$'nin alt modüllerinin her artan zinciri duruyorsa, $R$-modülü $M$ **artan zincir koşulu**nu (ascending chain condition) sağlar. $R$ halkası, $R$-modülü olarak bu koşulu sağlıyorsa, yani $R$'nin ideallerinin her artan zinciri duruyorsa, halka da bu koşulu sağlar.
:::

::: lean def:noeth-acc
:::

Bölüm 4, koşulu esas ideal bölgeleri için ispatladı (@lem:ufd-ascending-principal). İspat zincirin birleşimini aldı ve onun üretecini kullandı. Her alt modül sonlu üreteçli olduğunda aynı fikir işe yarar ve karşıtı da doğrudur. Koşulun üçüncü biçimi maksimal elemanlardan söz eder: alt modüllerin bir $\mathcal{S}$ kümesinin bir $N$ elemanına, $\mathcal{S}$'nin hiçbir elemanı $N$'yi kesin olarak kapsamıyorsa $\mathcal{S}$'de *maksimal* denir.

::: theorem thm:noeth-equivalent (Zincir koşulunun üç biçimi)
Bir $R$-modülü $M$ için aşağıdakiler denktir.

1. $M$ artan zincir koşulunu sağlar.
2. $M$'nin alt modüllerinin boş olmayan her kümesinin bir maksimal elemanı vardır.
3. $M$'nin her alt modülü sonlu üreteçlidir.
:::

::: proof
1'den 2 çıkar. $\mathcal{S}$, maksimal elemanı olmayan, alt modüllerin boş olmayan bir kümesi olsun. $N_1 \in \mathcal{S}$ seçin. $N_1$ maksimal olmadığı için $\mathcal{S}$'de $N_1$'i kesin olarak kapsayan bir $N_2$ vardır. $N_2$ maksimal olmadığı için $\mathcal{S}$'de $N_2$'yi kesin olarak kapsayan bir $N_3$ vardır ve böyle sürer. Bu, hiç durmayan bir $N_1 \subsetneq N_2 \subsetneq N_3 \subsetneq \cdots$ zinciri verir.

2'den 3 çıkar. $N$ bir alt modül olsun ve $\mathcal{S}$, $N$'nin sonlu üreteçli alt modüllerinin kümesi olsun. $\mathcal{S}$, $0$'ı içerir, bu yüzden boş değildir. $N_0$ bir maksimal eleman olsun. $N_0 \neq N$ ise $N_0$'ın dışında kalan bir $m \in N$ seçin. O zaman $N_0 + Rm$ sonlu üreteçlidir, $N$'nin içindedir ve $N_0$'ı kesin olarak kapsar. Bu, $N_0$'ın seçimiyle çelişir. Demek ki $N = N_0$ sonlu üreteçlidir.

3'ten 1 çıkar. $N_1 \subseteq N_2 \subseteq \cdots$ bir zincir ve $N$ de birleşimi olsun. Birleşim bir alt modüldür: $N$'nin iki elemanı bir $N_k$ ve $N_l$ içinde bulunur, yani ikisi de $N_{\max(k, l)}$ içindedir. Toplamları ve katları da öyledir. 3'e göre $N$, sonlu sayıda $m_1, \dots, m_r$ elemanıyla üretilir. Her $m_i$ bir $N_{k_i}$ içinde bulunur. $n$, $k_i$ sayılarının en büyüğü olsun. O zaman bütün $m_i$ elemanları $N_n$ içindedir. Bu yüzden $m \geq n$ için $N \subseteq N_n \subseteq N_m \subseteq N$ olur ve zincir $n$'de durur.
:::

::: lean thm:noeth-equivalent
:::

İlk adım $N_2, N_3, \dots$ elemanlarını birbiri ardına seçer, yani sonsuz bir seçim dizisi kurar. Bu, kitabın kabul ettiği F3'teki bağımlı seçim aksiyomunu kullanır. Üçüncü adım, bir üreteç yerine $r$ üreteç alınmış @lem:ufd-ascending-principal ispatıdır.

::: definition def:noeth-noetherian-module (Noether modülü)
Bir $R$-modülü, @thm:noeth-equivalent içindeki üç koşulu sağlıyorsa bir **Noether modülü**dür (Noetherian module).
:::

::: lean def:noeth-noetherian-module
:::

::: definition def:noeth-noetherian-ring (Noether halkası)
Bir $R$ halkası, kendi üzerinde bir Noether modülü ise bir **Noether halkası**dır (Noetherian ring). Aynı anlama gelen ifadeler şunlardır: $R$'nin ideallerinin her artan zinciri durur, ya da boş olmayan her ideal kümesinin bir maksimal elemanı vardır, ya da $R$'nin her ideali sonlu üreteçlidir.
:::

::: lean def:noeth-noetherian-ring
:::

Üçüncü biçim, en sık test ettiğimiz biçimdir. İkinci biçim, ispatlarda en sık kullandığımız biçimdir. Bir tümevarımın yerini alır: her idealin bir özelliği olduğunu ispatlamak için, bu özelliği taşımayan idealler arasında maksimal olan bir ideal alınır ve bir çelişkiye ulaşılır. Bu akıl yürütmeye *Noether tümevarımı* denir.

## İlk örnekler

::: proposition prop:noeth-pid (Esas ideal bölgeleri Noether halkasıdır)
Her cisim ve her esas ideal bölgesi bir Noether halkasıdır. $\mathbb{Z}$, bir $F$ cismi için $F[x]$, Gauss tam sayıları $\mathbb{Z}[i]$ ve $\mathbb{Z}/n$ halkaları da öyledir.
:::

::: proof
Bir esas ideal bölgesinde her ideal tek bir elemanla üretilir, bu yüzden 3. biçim geçerlidir. Bir cismin yalnızca $0$ ve $(1)$ idealleri vardır ve cisim bir esas ideal bölgesidir. $\mathbb{Z}$, $F[x]$ ve $\mathbb{Z}[i]$ Öklid bölgesidir (Bölüm 4), dolayısıyla esas ideal bölgesidir (@thm:ufd-euclidean-pid). $\mathbb{Z}/n$ halkasının yalnızca sonlu sayıda ideali vardır, bu yüzden her zincir durur.
:::

::: lean prop:noeth-pid
:::

$n$ asal değilse $\mathbb{Z}/n$ halkası bir tamlık bölgesi değildir ama yine de Noether halkasıdır. Aynı gerekçeyle her sonlu halka bir Noether halkasıdır.

::: example ex:noeth-infinitely-many (Sonsuz sayıda değişken)
$R = \mathbb{Z}[x_1, x_2, x_3, \dots]$, sayılabilir sonsuz sayıda değişkenli polinomların halkası olsun. Her eleman, bu değişkenlerden sonlu sayıda olanının bir polinomudur. Şu zincir
$$ (x_1) \subseteq (x_1, x_2) \subseteq (x_1, x_2, x_3) \subseteq \cdots $$
hiç durmaz. Gerçekten de, $x_1, \dots, x_n$ değişkenlerini $0$'a götüren ve öteki değişkenleri sabit bırakan $R \to R$ homomorfizması $(x_1, \dots, x_n)$ idealini sıfırlar ama $x_{n+1}$'i sıfırlamaz. Dolayısıyla $x_{n+1} \notin (x_1, \dots, x_n)$ olur ve her adım kesindir. $R$ bir Noether halkası değildir ve zincirin birleşimi olan $(x_1, x_2, \dots)$ ideali sonlu üreteçli değildir. @fig:noeth-chain içindeki resim bu zinciri, $\mathbb{Z}$'de duran bir zincirin yanında gösterir.
:::

::: figure fig:noeth-chain {fig=a4-noeth-chain width=0.85}
İki artan ideal zinciri. Solda: $\mathbb{Z}$'de her adım bir üreteç ekler, $(12) \subseteq (12, 18) = (6) \subseteq (6, 15) = (3) \subseteq (3, 10) = (1)$, ve zincir $(1)$'de durur. Sağda: $\mathbb{Z}[x_1, x_2, \dots]$'de her adım yeni bir değişken ekler ve zincir hiç durmaz.
:::

::: pitfall pit:noeth-subring (Bir Noether halkasının alt halkası)
Bir Noether halkasının alt halkası Noether halkası olmak zorunda değildir. @ex:noeth-infinitely-many içindeki $\mathbb{Z}[x_1, x_2, \dots]$ halkası bir tamlık bölgesidir, bu yüzden kesirler cisminin içinde yer alır (Bölüm 3). Bir cisim Noether halkasıdır ve bu alt halka değildir. Sonraki kısım, bölüm halkalarının alt halkalardan daha iyi davrandığını gösterir.
:::

Noether halkası olmayan halkalar analizde de bulunur. $\mathbb{R} \to \mathbb{R}$ sürekli fonksiyonlarının halkasında $I_n$, $[n, \infty)$ üzerinde sıfır olan fonksiyonların kümesi olsun. $I_n$ kümeleri idealdir ve $I_1 \subsetneq I_2 \subsetneq \cdots$ olur, çünkü $[n + 1, \infty)$ üzerinde sıfır olan ve $n$'de sıfır olmayan bir fonksiyon $I_{n+1}$ içindedir, $I_n$ içinde değildir. Dolayısıyla bu halka bir Noether halkası değildir.

::: check chk:noeth-acc
1. $\mathbb{Z}$'nin ideallerinden, $(90)$'dan başlayan ve dört kesin adımı olan bir artan zincir bulun. $(90)$'dan başlayan hiçbir zincirin dörtten fazla kesin adımı neden olamaz?
2. Şu halkalardan hangileri Noether halkasıdır: $\mathbb{Q}$, $\mathbb{Z}/12$, $\mathbb{Z}[x_1, x_2, \dots]$, $\mathbb{R}[x]$?
3. @thm:noeth-equivalent içinde $M = \mathbb{Z}$ alın ve $\mathcal{S}$, $n \geq 2$ olan $(n)$ ideallerinin kümesi olsun. $\mathcal{S}$'nin maksimal elemanlarını bulun.
:::
