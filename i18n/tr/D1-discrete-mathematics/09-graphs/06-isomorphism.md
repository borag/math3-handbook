---
title: İzomorfizma
source: content/D1-discrete-mathematics/09-graphs/06-isomorphism.md
source_hash: "329a55d9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir çizge, köşelerden oluşan bir küme ile ikililerden oluşan bir kümedir ve köşelerin adları yalnızca addır. Kasabaları farklı bir sırayla numaralandırdığımızda yol ağı değişmez. Bu kısım, iki çizgenin adlar farkıyla ne zaman aynı olduğunu ve iki çizgenin aynı olmadığını nasıl göstereceğimizi anlatır.

## Aynı çizge, başka adlar

@fig:isomorphic-pair içindeki resim bir çizgeyi iki kez çizer. Solda bu çizge $K_{3,3}$'tür: tek etiketler bir sırada, çift etiketler öbür sırada durur. Sağda aynı altı köşe bir altıgenin çevresinde durur. Ayrıtlar altı kenar ile üç uzun köşegendir ve bunlar yine tek ve çift etiketlerden oluşan dokuz ikilidir. Yani iki çizim aynı köşe kümesini ve aynı ayrıt kümesini gösterir: bunlar tek bir çizgedir.

::: figure fig:isomorphic-pair {fig=d1-isomorphic-pair width=0.85}
$K_{3,3}$'ün iki çizimi. Solda: $\{1, 3, 5\}$ ve $\{2, 4, 6\}$ tarafları iki sırada. Sağda: köşeler bir altıgenin çevresinde, altı kenar ve üç uzun köşegen $14$, $25$, $36$ ile. Her ayrıt, etiketi tek sayı olan bir köşeyi etiketi çift sayı olan bir köşeye bağlar.
:::

Şimdi altıgenin köşelerini sırayla $a, b, c, d, e, f$ olarak yeniden adlandırın. Yeni çizge $H$'nin köşeleri başka olduğu için $K_{3,3}$'e eşit değildir, ama $1 \mapsto a$, $2 \mapsto b$, ..., $6 \mapsto f$ fonksiyonu birinin ayrıtlarını tam olarak ötekinin ayrıtlarına taşır. Sonraki tanım bu fikre dayanır.

::: definition def:graph-isomorphism (İzomorfizma)
$G$ ve $H$ birer çizge olsun. $G$'nin her $u, v$ köşesi için şu koşulu sağlayan birebir örten bir $f\colon V(G) \to V(H)$ fonksiyonuna $G$'den $H$'ye bir **izomorfizma** (isomorphism) denir:
$$ uv \in E(G) \iff f(u) f(v) \in E(H) . $$
$G$'den $H$'ye bir izomorfizma varsa çizgeler **izomorf**tur ve $G \cong H$ yazarız.
:::

::: lean def:graph-isomorphism
:::

Koşulun iki yönü vardır. Bir ayrıt bir ayrıta, ayrıt olmayan bir ikili de ayrıt olmayan bir ikiliye gider. $f$ birebir örten olduğu için $f$, $E(G)$'den $E(H)$'ye birebir örten bir fonksiyon verir. Bu yüzden izomorf çizgelerin ayrıt sayısı aynıdır.

::: proposition prop:graph-isomorphism-equivalence (İzomorfizma bir denklik bağıntısıdır)
Her $G$, $H$, $K$ çizgesi için: $G \cong G$; $G \cong H$ ise $H \cong G$; $G \cong H$ ve $H \cong K$ ise $G \cong K$.
:::

::: proof
$V(G)$ üzerindeki birim fonksiyon $G$'den $G$'ye bir izomorfizmadır. $f$, $G$'den $H$'ye bir izomorfizma ise tersi $f^{-1}$ birebir örtendir ve $x = f(u)$, $y = f(v)$ için koşul $f^{-1}(x) f^{-1}(y) \in E(G) \iff xy \in E(H)$ biçimini alır. Yani $f^{-1}$, $H$'den $G$'ye bir izomorfizmadır. $f\colon G \to H$ ve $g\colon H \to K$ birer izomorfizma ise $g \circ f$ birebir örtendir ve $uv \in E(G) \iff f(u)f(v) \in E(H) \iff g(f(u)) g(f(v)) \in E(K)$ olur.
:::

::: lean prop:graph-isomorphism-equivalence
:::

Böylece çizgeler [izomorfizma sınıfları]{.idx} oluşturur. “Petersen çizgesi” ya da “$C_5$ döngüsü” dediğimizde bir sınıfı kastederiz: içindeki herhangi bir çizge işimizi görür. Bu sınıflar [etiketsiz çizgeler]{.idx}dir; sabit bir $V$ kümesi üzerindeki çizgeler ise [etiketli çizgeler]{.idx}dir.

::: example ex:graph-c5-self-complementary ($C_5$ kendi tümleyenine izomorftur)
$G = C_5$ olsun ve ayrıtları $12$, $23$, $34$, $45$, $51$ olsun. Tümleyeninin ayrıtları öbür beş ikilidir: $13$, $35$, $52$, $24$, $41$. Bunlar $1, 3, 5, 2, 4$ döngüsünü oluşturur. $f(1) = 1$, $f(2) = 3$, $f(3) = 5$, $f(4) = 2$, $f(5) = 4$ olan $f$ fonksiyonu altında $12 \mapsto 13$, $23 \mapsto 35$, $34 \mapsto 52$, $45 \mapsto 24$ ve $51 \mapsto 41$ olur. Bunlar $\overline{G}$'nin beş ayrıtıdır. Bu birebir örten fonksiyon 5 ayrıtı 5 ayrıta götürür, dolayısıyla ayrıt olmayan 5 ikiliyi de ayrıt olmayan 5 ikiliye götürür. Yani $f$ bir izomorfizmadır ve $C_5 \cong \overline{C_5}$.
:::

## Değişmezler

İki çizgenin izomorf olduğunu göstermek için bir izomorfizma verir ve ayrıtları kontrol ederiz. İzomorf olmadıklarını göstermek için $n!$ birebir örten fonksiyonun hepsini elle denemek olmaz. Bir çizgenin sahip olduğu, ötekinin sahip olmadığı bir özellik buluruz.

::: definition def:graph-invariant (Değişmez)
Birbirine izomorf herhangi iki çizge için aynı olan bir özelliğe ya da sayıya **çizge değişmezi** (graph invariant) denir.
:::

::: lean def:graph-invariant
:::

::: proposition prop:isomorphism-invariants (Bazı değişmezler)
$G \cong H$ ise $G$ ve $H$'nin köşe sayısı, ayrıt sayısı, derece dizisi ve üçgen sayısı aynıdır ve $\overline{G} \cong \overline{H}$ olur.
:::

::: proof
$f$, $G$'den $H$'ye bir izomorfizma olsun. $f$ köşeler üzerinde birebir örtendir ve ayrıtlar üzerinde de birebir örten bir fonksiyon verdiğini gördük. Bir $v$ köşesi için $f$, $v$'nin komşularını $f(v)$'nin komşularına götürür ve $f(v)$'nin her komşusu, $v$'nin bir $u$ komşusu için $f(u)$ biçimindedir. Yani $f$, $N(v)$'yi $N(f(v))$ üzerine götürür ve $\deg_H f(v) = \deg_G v$ olur. Böylece $H$'nin dereceler listesi, $G$'nin dereceler listesinin başka bir sıradaki hâlidir ve sıralanmış listeler aynıdır. $G$'nin bir $\{u, v, w\}$ üçgeninin üç ikilisi $E(G)$'dedir, dolayısıyla $\{f(u), f(v), f(w)\}$, $H$'nin bir üçgenidir. $f^{-1}$ ile aynı akıl yürütme $H$'nin üçgenlerini geri götürür, bu yüzden sayılar aynıdır. Son olarak $f$, ayrıt olmayan ikilileri iki yönde de ayrıt olmayan ikililere götürür. Bu da $\overline{G}$'den $\overline{H}$'ye bir izomorfizma olmanın koşuludur.
:::

::: lean prop:isomorphism-invariants
:::

Bir değişmez çizgeleri ancak birbirinden ayırabilir. İki çizge @prop:isomorphism-invariants içindeki bütün değişmezlerde aynı olup yine de izomorf olmayabilir, ama birinde farklıysalar izomorf değildir. @fig:non-isomorphic içindeki resim, 6 köşeli, 9 ayrıtlı ve derece dizisi $(3, 3, 3, 3, 3, 3)$ olan iki çizgeyi gösterir. Prizmanın iki üçgeni vardır. $K_{3,3}$ çizgesinin hiç üçgeni yoktur: iki parçalıdır ve bir üçgen, köşelerinden ikisinin aynı tarafta olmasını gerektirirdi. Dolayısıyla izomorf değildirler.

::: figure fig:non-isomorphic {fig=d1-non-isomorphic width=0.85}
Altı köşeli iki kübik çizge. Solda: üçgeni olmayan $K_{3,3}$. Sağda: üç ayrıtla bağlanmış, renkli iki üçgeni olan prizma. Derece dizileri aynıdır ama üçgen sayıları aynı değildir.
:::

Sonraki bölümler bileşen sayısı (Bölüm 10) ve kromatik sayı (Bölüm 13) gibi başka değişmezler ekler. Her biri bir sınama daha verir.

::: pitfall pit:graph-same-degrees (Eşit derece dizileri yetmez)
“İki çizgenin de derece dizisi $(3, 3, 3, 3, 3, 3)$, bu yüzden izomorftur” cümlesi yanlıştır; @fig:non-isomorphic içindeki resim bunu gösterir. Eşit değişmezler gerekli bir koşuldur. Bir izomorfizmayı ispatlamak için birebir örten fonksiyonu verin ve bütün ayrıtları kontrol edin.
:::

## Kaç çizge var?

::: proposition prop:graph-count-labelled (Etiketli çizgeler)
$n$ köşeden oluşan sabit bir küme üzerindeki çizge sayısı $2^{\binom{n}{2}}$'dir.
:::

::: proof
$V$ üzerindeki bir çizge, ayrıt kümesinin seçilmesidir ve bu küme $V$'nin $\binom{n}{2}$ ikilisinin herhangi bir alt kümesidir. $\binom{n}{2}$ elemanlı bir kümenin $2^{\binom{n}{2}}$ alt kümesi vardır.
:::

::: lean prop:graph-count-labelled
:::

$n = 3$ için bu, 8 etiketli çizge verir, ama izomorfizma farkıyla yalnızca 4 çizge vardır: her ayrıt sayısı için bir tane. Bir izomorfizma sınıfı, $V$ üzerinde en çok $n!$ etiketli çizge içerir; $V$'nin kendi üzerine her birebir örten fonksiyonu için bir tane, çoğu zaman da daha azı. Bu yüzden $n$ köşeli etiketsiz çizgelerin sayısı en az şudur:
$$ \frac{2^{\binom{n}{2}}}{n!} . $$ {#eq:graph-unlabelled-bound}
$n = 1, 2, 3, 4$ için sayılar $1, 2, 4, 11$'dir ve @exr:graph-unlabelled-four alıştırması bu 11 çizgeyi çizer. Sınır küçük $n$ için zayıftır, ama büyük $n$ için sınıfların hemen hepsi tam $n!$ üyeye sahiptir, bu yüzden sınır sayımın doğru büyüklüğünü verir.

$n$ köşeli iki çizgenin izomorf olup olmadığına $n$'ye göre polinom bir sürede karar veren bir algoritma bilinmiyor. Babai 2016'da, bir $c$ sabiti için $\exp\big((\log n)^c\big)$ süresinin yettiğini gösterdi [@babai2016].

::: check chk:graph-isomorphism
1. $P_4$ yolu ile $K_{1,3}$ yıldızı izomorf mudur? Bir değişmez ya da bir izomorfizma verin.
2. $\{1, 2, 3, 4\}$ üzerinde tam 2 ayrıtlı kaç etiketli çizge vardır? Bunlar kaç izomorfizma sınıfına ayrılır?
3. $\overline{P_4} \cong P_4$ olduğunu gösterin.
:::
