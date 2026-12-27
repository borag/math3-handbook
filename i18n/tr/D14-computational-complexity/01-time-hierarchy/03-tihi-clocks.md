---
title: Saatler
source: content/D14-computational-complexity/01-time-hierarchy/03-tihi-clocks.md
source_hash: "44048b23"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir makinenin $T(n)$ adım sonra durabilmesi için önce $T(n)$'nin ne kadar büyük olduğunu, en çok yaklaşık $T(n)$ adımda bulması gerekir. $m \geq 1$ sayısının ikili gösterimi için $\operatorname{bin}(m)$, bu gösterimin uzunluğu için $\ell(m) = \lfloor \log m \rfloor + 1$ yazalım.

::: definition def:tihi-constructible (Zaman kurulabilir fonksiyon) {lean="none: Mathlib has no such bounds"}
$T(n) \geq n + 1$ koşulunu sağlayan bir $T \colon \mathbb{N} \to \mathbb{N}$ fonksiyonunu bir makine fonksiyonun kendi zamanında hesaplıyorsa, bu fonksiyona [[time-constructible-function|**zaman kurulabilir fonksiyon**]] (time-constructible function) denir. Bu şu demektir: makine her $x$ girdisinde çıktı şeridine $\operatorname{bin}(T(|x|))$ yazar ve en çok $c \, T(|x|)$ adımda durur; burada $c$ bir sabittir.
:::

Alışılmış sınırlar bu türdendir, çünkü toplamlar ve çarpımlar bu özelliği korur.

::: proposition prop:tihi-constructible (Kurulabilir sınırlar) {lean="none: Mathlib has no such bounds"}
1. $S$ ve $T$ zaman kurulabilir ise $S + T$, $S \cdot T$ ve her $k \geq 1$ için $T^k$ da zaman kurulabilirdir.
2. $k \geq 1$ için $n^k$, $n\lceil \log n \rceil$ ve $2^n$ fonksiyonları zaman kurulabilirdir; her biri, $n + 1$'den küçük olduğu yerde $n + 1$ değeriyle alınır.
:::

::: proof
1. Her iki ikili gösterimi iki çalışma şeridinde hesaplayın; arada girdi kafası $1$ hücresine geri yürür. Bu, $O(S(n) + T(n))$ adım alır. Gösterimlerin toplamı $O(\ell(S(n)) + \ell(T(n)))$ adım daha alır. Çarpım için okulda öğrenilen yöntem, birinci gösterimin her basamağı için ikinci gösterimin kaydırılmış bir kopyasını ekler ve bu $O(\ell(S(n)) \, \ell(T(n)))$ adım alır. $\ell(m) \leq m$ olduğundan bu maliyetler en çok sonuçların mertebesindedir. $T^k$ için bunu tekrarlayın.
2. Makine $x$'i soldan sağa okur ve her harf için bir çalışma şeridindeki ikili sayaca $1$ ekler. $f$ basamak değiştiren bir artırma en çok $2f$ harekete mal olur ve $n$ artırmanın hepsi birlikte $2n$'den az basamak değiştirir (D12, @thm:amz-counter). Böylece $O(n)$ adımdan sonra makinenin elinde $\operatorname{bin}(n)$ vardır. Bu gösterimler üzerinde birkaç işlem $\operatorname{bin}(n^k)$ ve $\operatorname{bin}(n + 1)$ gösterimlerini verir ve büyük olanı çıktıdır. Bu işlemler sabit bir $k$ için $O(\log^2 n)$ adım alır. $n \geq 2$ için $\lceil \log n \rceil = \ell(n - 1)$ olur. Bu yüzden makine $1$ çıkarır, basamakları sayar ve $n$ ile çarpar. Son olarak $\operatorname{bin}(2^n)$, bir $1$ ve ardından gelen $n$ sıfırdır; makine bunu girdiyi okurken yazar.
:::

::: example ex:tihi-nlogn ($n\lceil \log n \rceil$ için bir saat)
$|x| = 1000$ olsun. Sayaç $\operatorname{bin}(1000) = 1111101000$ gösterimine ulaşır ve bu gösterimde altı tane bir vardır. D12'deki kesin sayıma göre sayaç $2 \cdot 1000 - 6 = 1994$ basamak değiştirmiştir. $999$ sayısının gösteriminin $10$ basamağı vardır, dolayısıyla $\lceil \log 1000 \rceil = 10$ olur. Çarpım $1000 \cdot 10 = 10\,000$ olur ve gösterimi $14$ basamaklı $10011100010000$ gösterimidir. Böylece saat birkaç bin adım sonra kurulmuş olur.
:::

Kurulabilir olmayan sınırlar da vardır. @thm:tihi-gap kurulabilir olmayan hesaplanabilir bir sınır verir ve @exr:tihi-not-constructible bunun ispatını ister.

## Saatli bir makine

::: lemma lem:tihi-clock (Bir makine için saat) {lean="none: Mathlib does not count the steps of such machines"}
$T$ zaman kurulabilir olsun ve $M$ herhangi bir makine olsun. Uzunluğu $n$ olan her $x$ girdisinde $O(T(n))$ adım sonra duran bir $M^T$ makinesi vardır. $M$, $x$ üzerinde en çok $T(n)$ adımda durursa $M^T$ aynı cevabı verir. Aksi hâlde $M^T$, $x$'i reddeder. $O(T(n))$ içindeki sabit $T$'ye bağlıdır, $M$'ye bağlı değildir.
:::

::: proof
$M^T$ makinesinde $M$'nin çalışma şeritleri ve saat için başka şeritler vardır. Makine önce saat için ayrılan bir şeride $\operatorname{bin}(T(n))$ yazar ve girdi kafasını $1$ hücresine geri getirir. Sonra iki eylemi tekrarlar: saatten $1$ çıkarır ve öbür şeritlerde $M$'nin bir adımını yapar. $M$ durduğunda $M$'nin cevabıyla durur; saat bundan önce $0$ olursa reddeder.

Bir çıkarma birçok basamağı değiştirebilir. Ama $T(n)$'den $0$'a geri saymak, $0$'dan $T(n)$'ye ileri saymakla aynı basamakları ters sırada değiştirir. Bu yüzden bütün çıkarmalar birlikte $2 \, T(n)$'den az basamak değiştirir ve $O(T(n))$ adıma mal olur.
:::

Böylece $\mathrm{DTIME}(T)$ içindeki her kümenin, kuruluşu gereği $O(T(n))$ zamanda duran bir makinesi vardır. Bu, $\mathrm{P}$ içindeki bütün kümelerin bir listesini verir.

::: proposition prop:tihi-clocked-list (P için saatli makinelerin bir listesi) {lean="none: Mathlib has no machine with a clock"}
Öyle $P_1, P_2, \dots$ makineleri ve $p_1, p_2, \dots$ polinomları vardır ki her $j$ için $P_j$, $p_j$ zamanda çalışır ve $\mathrm{P}$, en az bir $P_j$'nin karar verdiği kümelerin sınıfıdır. Bir algoritma, $P_j$'nin bir kodunu ve $p_j$ polinomunu $j$'den hesaplar.
:::

::: proof
$k \geq 1$ için $T_k(n) = n^k + k$ olsun; o hâlde $T_k(n) \geq n + 1$ olur. Bu fonksiyon @prop:tihi-constructible ispatı gereğince kurulabilirdir ve bu ispat onu hesaplayan makineyi de verir. Pozitif tam sayılardan oluşan $(i, k)$ ikililerini $j = 1, 2, \dots$ ile numaralayın. $j$, $(i, k)$ ikilisinin numarası ise $P_j$, @lem:tihi-clock ile verilen $M_i^{T_k}$ makinesi olsun. Lemmanın ispatı bir kuruluştur, bu yüzden bir algoritma $P_j$'nin tablosunu yazar. Bu ispat ayrıca, $P_j$ makinesi $p_j(n) = c_k (n^k + k)$ zamanda çalışacak şekilde açık bir $c_k$ sabiti verir.

Böylece her $P_j$, $\mathrm{P}$ içindeki bir kümeye karar verir. Tersine, bir $M = M_i$ makinesi $A$'ya $c \max(n^a, n + 1)$ zamanda karar versin; burada $a, c \geq 1$ tam sayılardır. $k = a + 1 + 2c$ alın. $n \leq 1$ için zaman en çok $2c \leq T_k(n)$ olur. $n \geq 2$ için $\max(n^a, n + 1) \leq n^{a + 1}$ ve $n^{2c} \geq c$ olur, dolayısıyla zaman en çok $n^k \leq T_k(n)$ olur. Böylece $(i, k)$ ikilisine karşılık gelen $P_j$ makinesi $A$'ya karar verir.
:::

Liste, baştaki $M_i$ makinelerinden hangilerinin hızlı olduğunu söylemez. Yavaş olanların her birini keser. Bundan iyisini yapamayız.

::: pitfall pit:tihi-which-are-fast (Hiçbir algoritma hızlı makineleri bulmaz)
Hiçbir algoritma, $M_1, M_2, \dots$ makinelerinden polinom zamanda çalışanları bulmaz. $M$ bir makine ve $w$ bir kelime olsun. $x$ girdisinde $M$'yi $w$ üzerinde $|x|$ adım çalıştıran bir $M'$ makinesi kurun. $M$ o ana kadar durmamışsa $M'$ durur. Aksi hâlde $M'$, $2^{|x|}$ adım daha sürer. Böylece $M'$ ancak ve ancak $M$, $w$ üzerinde durmuyorsa polinom zamanda çalışır ve hızlı makineleri bulan bir algoritma durma problemine karar verirdi; bu, @thm:halt-halting ile çelişir. Bir ispatın $\mathrm{P}$ içindeki bütün kümelerin üzerinden geçmesi gerektiğinde saatli listeyi kullanın.
:::

::: check chk:tihi-clocks
1. $T(n) = n + \lfloor \log(n + 1) \rfloor + 1$ neden zaman kurulabilirdir?
2. Bir sayaç $1024$'ten $0$'a geri sayarken kaç basamak değişir?
3. @prop:tihi-clocked-list içindeki listenin iki $j$ numarası aynı $A$ kümesine ait. Bu bir sorun mudur?
:::
