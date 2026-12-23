---
title: Varyantlar
source: content/F5-computability/02-turing-machines/04-turm-variants.md
source_hash: "8dee05c8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:turm-machine kısmındaki tanım bazı seçimler yaptı: tek şerit, iki yönde sonsuz, tek kafa, herhangi bir sonlu alfabe. Başka seçimler başka makineler verir ve bu kısım onların aynı fonksiyonları hesapladığını gösterir. Sol ucu olan bir şerit, iki simge ya da birkaç şerit yalnızca adım sayısını değiştirir ve bunu sınırlayabileceğimiz bir miktarda yapar. Birkaç şerit için sınır bir karedir ve Bölüm 14 bunu kullanır.

## Tek ucu olan şerit

D12'deki makinenin (@def:npc-turing-machine) şeridinde $0, 1, 2, \dots$ hücreleri vardır ve $0$ hücresinde sola gitmek kafayı $0$ hücresinde tutar. @def:turm-machine tanımındaki makinelerden böyle bir şeridi olanına *tek yönlü makine* diyelim. Çalışmaları @def:turm-configuration tanımındaki gibi tanımlanır; yalnızca sola gitmede $i - 1$ yerine $\max(i - 1, 0)$ alınır.

::: theorem thm:turm-one-way (Tek yönlü ve çift yönlü şeritler) {lean="none: the proof builds a simulation of one machine by another, and it is long"}
1. Her tek yönlü $M$ makinesi için, çift yönlü şeritli bir $M'$ makinesi vardır ve her girdide $M'$ ancak ve ancak $M$ duruyorsa durur. O zaman $M'$ şeridinin $0, 1, 2, \dots$ hücrelerinde aynı içerik, $-1$ hücresinde bir $\triangleright$ işareti ve $-2, -3, \dots$ hücrelerinde boşluklar bulunur. $M$, $t$ adımdan sonra duruyorsa $M'$ en çok $2t + 2$ adımdan sonra durur.
2. Çift yönlü şeritli her $M$ makinesi için, tek yönlü bir $M'$ makinesi vardır ve her girdide $M'$ ancak ve ancak $M$ duruyorsa durur, hem de aynı sayıda adımdan sonra. $M'$ şeridi, $M$ şeridinin $0$ hücresinden katlanmış hâlini tutar.
:::

::: proof
1. $M'$ önce $-1$ hücresine yeni bir $\triangleright$ simgesi yazar ve $2$ adımda $0$ hücresine döner. Sonra $M$ satırlarını çalıştırır. Sola gitme $\triangleright$ üzerine düşerse bir adım daha sağa gider. Bu, kafayı $M$'nin hareketinin yaptığı gibi $0$ hücresine koyar. $M$'nin her adımı $M'$ için en çok $2$ adıma mal olur. İşaret $-1$ hücresinde kalır; temiz bir şerit bırakması gereken bir makine, işarete gidip dönme maliyetiyle onu sonda silebilir.

2. $M'$ makinesinin $i \ge 0$ hücresi bir $(\tau(i), \tau(-i - 1))$ ikilisini tutar: üst iz $M$ makinesinin $0, 1, 2, \dots$ hücrelerini, alt iz ise onların altına katlanmış $-1, -2, \dots$ hücrelerini tutar. Girdinin bir $a$ simgesi $(a, \sqcup)$ ikilisi olarak okunur. $M'$ makinesinin durumları $(q, s)$ ikilileridir; burada $s \in \{ \mathrm{up}, \mathrm{down} \}$, $M$'nin kafasının bulunduğu izdir. Üst izde $M$'nin bir hareketi, $M'$ için aynı harekettir. Alt izde ters harekettir: $M$ için $-i - 1$ hücresinden $-i - 2$ hücresine sola gitme, $M'$ için sağa gitmedir. Katlanma noktası $0$ hücresindedir. $M$ için $0$ hücresinden sola gitme, aynı hücrenin alt izi olan $-1$ hücresine gider. $M'$ bunu, kafayı orada tutan bir sola gitme ve durumda bir iz değişikliği ile yapar. $-1$ hücresinden sağa gitme aynı biçimde geri döner. $M'$ makinesi $0$ hücresinde olduğunu bilmek için, başlangıç durumu nerede olduğunu söylediğinden ilk adımında o hücreyi işaretler ve işareti sonra okur. Böylece $M$'nin her adımı, $M'$ için tek bir adımdır.
:::

## İki simge

Bir makine herhangi bir sonlu alfabe kullanabilir ve büyük bir alfabe adım ve durum kazandırır. Ama iki simge yeter. $2^\ell \ge |\Gamma|$ olan bir $\ell \ge 1$ ve birebir olan, $c(\sqcup) = \sqcup^\ell$ koşulunu sağlayan bir $c \colon \Gamma \to \{ \sqcup, 1 \}^\ell$ kodu seçin. Bir şeridin kodu, her hücreyi simgesinin kodunu tutan $\ell$ hücrelik bir blokla değiştirir.

::: proposition prop:turm-two-symbols (İki simge yeter) {lean="none: the proof builds a simulation of one machine by another, and it is long"}
Şerit alfabesi $\Gamma$ olan her Turing makinesi $M$ için, şerit alfabesi $\{ \sqcup, 1 \}$ olan ve şu özelliği taşıyan bir $M_2$ makinesi vardır. Her $w$ kelimesinin kodunda $M_2$ ancak ve ancak $M$ makinesi $w$ üzerinde duruyorsa durur ve durduğunda şeritte $M$ makinesinin son şeridinin kodu bulunur. $M$, $t$ adımdan sonra duruyorsa $M_2$ en çok $(3\ell + 2)t + \ell$ adımdan sonra durur.
:::

::: proof
$M_2$ kafasını, $M$ makinesinin kafa altındaki hücresinin bloğunun ilk hücresinde tutar. Bir adımı yapmak için bloğu $\ell$ adımda sağa doğru okur, okuduğunu geri yazar ve bitleri durumunda tutar. Şimdi $M$ kafasının altındaki $a$ simgesini bilir. $\delta(q, a)$ tanımsızsa durur. $\delta(q, a) = (b, D, p)$ ise sola geri adım atar ve $c(b)$ kodunu sağdan sola, $\ell + 1$ adımda yazar; öncesindeki bloğun son hücresinde biter. Sonra öncesindeki bloğun ilk hücresine $\ell - 1$ adımda ya da sonrasındaki bloğun ilk hücresine $\ell + 1$ adımda gider ve $p$ durumunu temsil eden duruma girer. $M$'nin bir adımı en çok $3\ell + 2$ adıma mal olur ve durma $\ell$ adıma mal olur. $M_2$ durumları üçlülerdir: $M$ makinesinin bir durumu, o ana kadar okunan bitler ve adımın evresi. Bunlar sonlu sayıdadır.
:::

Birli girdiler ve çıktılar yalnızca $1$ ve $\sqcup$ kullanır; bu yüzden @def:turm-computable tanımındaki $\mathbb{N}$ üzerindeki fonksiyonlarda kod yalnızca çalışmanın içinde gerekir. Girdiyi iki simgeli kodlara yeniden yazmak biraz özen ister, çünkü bir boşluk hiçbir şeyi işaretleyemez. @exr:turm-two-symbols-proof alıştırması aynı sonuca daha kısa bir yoldan, yazmaç makineleri üzerinden gider: Turing hesaplanabilir her fonksiyon, şerit alfabesi $\{ \sqcup, 1 \}$ olan bir makineyle hesaplanır.

## Birkaç şerit

::: definition def:turm-multitape (Birkaç şeritli makine)
Her biri kendi kafası olan $k \ge 1$ şeridi ve şu biçimde bir geçiş fonksiyonu olan makineye $k$ şeritli bir **çok şeritli Turing makinesi** (multi-tape Turing machine) denir:
$$ \delta \colon Q \times \Gamma^k \rightharpoonup \Gamma^k \times \{ \mathrm{L}, \mathrm{R}, \mathrm{S} \}^k \times Q . $$
Bir adımda kafaların altındaki $k$ simgeyi okur, her kafanın altına bir simge yazar, her kafayı sola ya da sağa oynatır veya hiç oynatmaz ($\mathrm{S}$, kal) ve durumu değiştirir. Girdi $1$. şerittedir, diğer şeritler boştur. Çıktı @def:turm-computable tanımındaki gibi $1$. şeritten okunur ve durduğunda diğer şeritler herhangi bir şey tutabilir.
:::

::: lean def:turm-multitape
:::

İki şeritli Pal2 makinesi palindromlara doğrusal sayıda adımda karar verir. Girdiyi $2$. şeride kopyalar, $1$. şeridin kafasını başa geri götürür, sonra $1$. şeridi ileri doğru okurken $2$. şeridi geriye doğru okur ve ilerledikçe $1$. şeridi siler. Uzunluğu $n$ olan bir palindromda $3n + 4$ adım alır. Tek şeritle Pal $\frac{(n + 1)(n + 2)}{2} + 1$ adım aldı ve @fig:turm-slowdown içindeki resmin sol yarısı ikisini karşılaştırır.

İkinci bir şerit güç eklemez, yalnızca hız ekler. Tek şeritli bir makine $k$ şeridi, @fig:turm-multitape içindeki resimdeki gibi tek bir şeridin izleri olarak tutabilir. Şeridinin her hücresi $2k$ izli bir sütundur: o yerde $k$ şeridin her birinin simgesi ve orada bulunan her kafa için bir işaret. Sütunların alfabesi $(\Gamma \times \{ 0, 1 \})^k$ sonludur. Uç işaretleri, bir kafanın ziyaret ettiği sütunları çerçeveler.

::: figure fig:turm-multitape {fig=f5-turm-multitape width=0.9}
Tek şerit olarak üç şerit. Yukarıda, kafaları $2$, $0$ ve $3$ hücrelerinde olan üç şeritli bir makine. Aşağıda, hücreleri altı izli sütunlar olan tek bir şerit: her şerit için simgeler ve onların altında o şeridin kafasının bulunduğu yerde bir nokta. $\triangleright$ ve $\triangleleft$ işaretleri sütunları çerçeveler.
:::

::: algorithm alg:turm-multitape (Tek şeritte $k$ şeridi simüle etmek)
1. girdi: $k$ şeritli bir $M$ makinesi ve uzunluğu $n$ olan bir $w$ kelimesi
2. $w$ kelimesinin soluna $\triangleright$ yazın. Sağa doğru tarayın ve $w$ kelimesinin her $a$ simgesini, $1$. izinde $a$, diğer izlerinde boşluklar olan sütuna çevirin; bütün kafa işaretlerini ilk sütuna koyun. Son sütundan sonra, $\triangleright$ işaretinden en az bir sütun uzağa $\triangleleft$ yazın ve $\triangleright$ işaretine geri yürüyün
3. $\triangleleft$ işaretine kadar sağa doğru tarayın ve her kafa işaretinin altındaki simgeyi durumda tutun; okunan simgeler $a_1, \dots, a_k$ olsun
4. $\delta(q, a_1, \dots, a_k)$ tanımsızsa durun; aksi hâlde $(b_1, \dots, b_k, D_1, \dots, D_k, p)$ olsun
5. $\triangleright$ işaretine kadar sola doğru tarayın; $i$ kafasının işaretinde $i$. ize $b_i$ yazın ve işareti $D_i$ yönünde bir sütun oynatın. İşaret $\triangleleft$ ya da $\triangleright$ üzerine giderse önce o işareti bir hücre dışarı alın, bu bir boş sütun ekler
6. $q \leftarrow p$ yapın ve 3. adıma gidin
:::

::: theorem thm:turm-multitape (Tek şerit birkaç şeridi simüle eder) {lean="none: the proof builds a simulation of one machine by another, and it is long"}
$k$ şeritli her çok şeritli Turing makinesi $M$ için, aynı kısmi fonksiyonu hesaplayan tek şeritli bir Turing makinesi $M'$ vardır. $M$, uzunluğu $n$ olan bir girdide $t$ adımdan sonra duruyorsa, $M'$ bu $t$ adımı simüle eder ve en çok
$$ (t + 1)(2n + 2t + 2k + 5) + 2n + 3 $$ {#eq:turm-square-bound}
adımda durur; girdi boşsa $n$ yerine $1$ alınır. Sonra çıktıyı yazmak için $O(n + t)$ adım daha gerekir. Böylece $M'$, $O((n + t)^2)$ adım alır; bu, $t \ge n$ olduğunda $O(t^2)$ eder.
:::

::: proof
$M'$, @alg:turm-multitape algoritmasını uygular. Durumları $M$ makinesinin durumunu, taramada o ana kadar okunan simgeleri, seçilen eylemi ve adımın evresini tutar; bunlar sonlu sayıdadır. İşaretler arasındaki sütunlar, $M$ makinesinin $k$ şeridini kafaların ziyaret ettiği hücrelerde tutar. $k$ şeridin diğer her hücresi boştur, bu yüzden izler her şeridin tamamını tutar. 3. adım kafaların altındaki simgeleri bulur ve 5. adım $M$ makinesinin yaptığı gibi yazar ve oynatır. $M$ adımları üzerinden tümevarımla, $i$ turdan sonra izler $M$ makinesinin $i$ adımdan sonraki konfigürasyonunu tutar. Böylece $M'$ ancak ve ancak $M$ duruyorsa durur ve durunca $1$. izi sade bir şeride çevirir, geri kalanı siler ve kafasını $1$. kafanın işaretine götürür. Bu bir tarama ve bir geri yürüyüştür, yani $O(n + t)$ adımdır.

Simülasyonun adımlarını sayalım. $w_i$, $i$ turdan sonra $\triangleright$ ile $\triangleleft$ arasındaki uzaklık olsun. Başlangıçta $w_0 = n + 1$. Bir kafa bir adımda en çok bir hücre oynar, bu yüzden her işaret bir turda en çok bir hücre dışarı gider ve $w_i \le n + 1 + 2i$ olur. 2. adım $1 + 2(n + 1) = 2n + 3$ adım alır. $i$. tur sağa ve sola tarar, $2w_i$ adım. Sağa giden bir kafa işareti, gidiş ve dönüş için $2$ adım daha harcar; dışarı giden uç işaretleri ise ikisi birlikte en çok $3$ adım daha harcar. Böylece tur en çok $2w_i + 2k + 3$ adım eder. $t$ tur ve geçiş bulamayan bir tarama daha vardır, bu yüzden toplam en çok şudur:
$$ 2n + 3 + \sum_{i = 0}^{t} \bigl( 2(n + 1 + 2i) + 2k + 3 \bigr) = 2n + 3 + (t + 1)(2n + 2t + 2k + 5) . $$
:::

Go fonksiyonu `SimulateOneTape`, her seferinde bir hücre oynayan tek bir kafayla @alg:turm-multitape algoritmasını uygular ve her hareketi sayar. $0^{40}$ girdisinde Pal2 makinesinin $124$ adımını $10\,795$ adımda simüle eder; bu sayı $124^2 = 15\,376$ değerinin altındadır ve @eq:turm-square-bound sınırı olan $42\,208$ değerinin çok altındadır. @fig:turm-slowdown içindeki resmin sağ yarısı, sayımı $t^2$ ile karşılaştırarak çizer. Kare, taramaların bedelidir: $M$ makinesinin her adımı, $M$ makinesinin ziyaret ettiği her yerin üzerinden bir yürüyüşe mal olur. Palindromlar için Hennie'nin alt sınırı, tek şeritli hiçbir simülasyonun genel olarak bu mertebede bir kayıptan kaçınamayacağını gösterir.

::: figure fig:turm-slowdown {fig=f5-turm-slowdown width=1.0}
İkinci bir şeridin neyi kazandırdığı ve simülasyonun neye mal olduğu, $n \le 40$ için $0^n$ girdilerinde. Solda, tek şeritli Pal makinesinin adımları $\frac{(n + 1)(n + 2)}{2} + 1$ ve iki şeritli Pal2 makinesinin adımları $3n + 4$. Sağda, Pal2 makinesinin tek şeritli simülasyonunun adımları (düz çizgi) ve Pal2 makinesinin $t = 3n + 4$ adımı için $t^2$ (kesikli çizgi). $n = 4$ değerinden itibaren simülasyon $t^2$ değerinin altında kalır.
:::

Tek şerit üzerinde birkaç kafası olan bir makine de aynı biçimde, her kafa için bir işaret izi kullanarak simüle edilir. İki boyutlu şeritli makineler de öyledir; bunlar @sec:turm-analysis kısmındaki satırları art arda yazma gerekçesiyle simüle edilir. Her varyant, @def:turm-machine tanımındaki makineyle aynı kısmi fonksiyonları hesaplar ve adım maliyeti bir polinomla sınırlıdır.

::: check chk:turm-variants
1. @thm:turm-one-way teoreminin 2. maddesinde, $M$ makinesinin $-3$ hücresini $M'$ makinesinin hangi hücresi ve hangi izi tutar? $M$ makinesinin $-3$ hücresinden sola gitmesi $M'$ makinesinin kafasını nereye götürür?
2. Bir makinenin $5$ simgesi var. @prop:turm-two-symbols önermesi hangi $\ell$ değerini kullanır ve $M$ makinesinin bir adımı $M_2$ makinesinin en çok kaç adımına mal olabilir?
3. @eq:turm-square-bound sınırını $k = 2$, $n = 8$ ve $t = 28$ için, yani Pal2 makinesinin $0^8$ üzerindeki çalışması için hesaplayın ve paketin saydığı $651$ adımla karşılaştırın.
:::
