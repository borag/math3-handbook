---
title: "Neden bütün alt kümeler değil: Vitali kümesi"
source: content/P1-probability/01-probability-spaces/08-ps-vitali.md
source_hash: "ab286c42"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sonlu ve sayılabilir modellerde $\Omega$'nın her alt kümesi bir olaydır. $[0, 1]$ üzerindeki düzgün olasılık için yalnızca Borel kümelerini aldık. Bu ihtiyat gerekli miydi? $[0, 1)$'in her alt kümesine, her aralığın uzunluğuyla ve sayılabilir toplamsallıkla uyumlu bir olasılık verebilir miyiz? 1905'te Giuseppe Vitali bunun yapılamayacağını gösterdi [@vitali1905]. Bu kısım onun ispatını verir. İspat, kümeler teorisinden tek bir araç kullanır: seçim aksiyomu. Bunun dışında yeni hiçbir şey kullanmaz.

## Çember üzerinde kaydırmalar

$[0, 1)$ aralığını, @sec:ps-uniform-interval içindeki çark gibi, uzunluğu 1 olan bir çember olarak düşünün. Çemberi $r \in [0, 1)$ kadar döndürmek, $x + r < 1$ ise $x$ noktasını $x + r$ noktasına, $x + r \ge 1$ ise $x + r - 1$ noktasına taşır. $A \subseteq [0, 1)$ için, $A$'nın döndürülmüş noktalarının kümesini $A_r$ ile yazarız. Adil bir olasılık, çemberi döndürdüğümüzde değişmemelidir: $\mathbb{P}(A_r) = \mathbb{P}(A)$.

Düzgün olasılık, Borel kümelerinde bu testi geçer. $[c, d) \subseteq [0, 1)$ aralığı için döndürülmüş küme, aynı uzunlukta tek bir aralıktır ya da uzunlukları toplamı $d - c$ olan $[c + r, 1)$ ve $[0, d + r - 1)$ aralıklarıdır. Yani $A \mapsto \mathbb{P}(A_r)$ ölçüsü her aralığa kendi uzunluğunu verir. @thm:uniform-interval-exists içindeki teklik sayesinde bu ölçü düzgün olasılıktır. Dolayısıyla her Borel kümesi $A$ için $\mathbb{P}(A_r) = \mathbb{P}(A)$ olur.

## Rasyonellere göre sınıflar

$[0, 1)$ içindeki $x$ ve $y$ için $x - y$ rasyonel ise bunlara denk deyin. Bu bir [[equivalence-relation|denklik bağıntısıdır]]: $x - x = 0$ rasyoneldir, $y - x = -(x - y)$ ve iki rasyonelin toplamı rasyoneldir. $x$'in [[equivalence-class|denklik sınıfı]], $q$ rasyonel olmak üzere $[0, 1)$ içindeki $x + q$ noktalarının kümesidir. $\mathbb{Q}$ sayılabilir olduğu için her sınıf sayılabilirdir. $[0, 1)$ sayılamaz olduğundan ve sayılabilir kümelerin sayılabilir birleşimi sayılabilir olduğundan, sınıfların sayısı sayılamazdır. Sınıflar $[0, 1)$'in bir [[partition|bölüntüsünü]] oluşturur. @fig:ps-vitali üç sınıfın bazı kısımlarını gösterir: $\mathbb{Q} \cap [0, 1)$ olan $0$ sınıfı, $\sqrt2 - 1$ sınıfı ve $\pi - 3$ sınıfı.

::: figure fig:ps-vitali {fig=p1-vitali width=1.0}
$[0, 1)$ aralığının rasyonellere göre sınıfları. İlk üç satır, paydası 6'ya kadar olan rasyoneller için üç sınıfın bazı noktalarını gösterir: $0$, $\sqrt2 - 1$ ve $\pi - 3$ sınıfları. Her sınıf $[0, 1)$ içinde yoğundur. Son satır, bir $V$ Vitali kümesinin bu üç sınıftaki noktalarını gösterir: her sınıftan bir nokta, yukarıdaki satırlarda daha büyük çizilmiştir.
:::

::: definition def:ps-vitali-set (Vitali kümesi)
Her sınıftan tek bir nokta içeren bir $V \subseteq [0, 1)$ kümesine **Vitali kümesi** (Vitali set) denir: her $x \in [0, 1)$ için $x - v \in \mathbb{Q}$ olacak biçimde tek bir $v \in V$ vardır.
:::

::: lean def:ps-vitali-set
:::

Bir Vitali kümesi elde etmek için, sayılamaz çoklukta sınıfın her birinden aynı anda bir nokta seçeriz. Seçim aksiyomu böyle bir seçimin var olduğunu söyler. Hiç kimse bir Vitali kümesini nokta nokta yazamaz ve bu, onun tuhaf doğasının bir işaretidir.

## Teorem

::: theorem thm:no-uniform-all-subsets (Bütün alt kümelerde adil olasılık yoktur)
$[0, 1)$'in bütün alt kümelerinin ailesinden $[0, 1]$ aralığına giden ve aşağıdaki üç özelliği taşıyan bir $\mathbb{P}$ fonksiyonu yoktur.

1. $\mathbb{P}([0, 1)) = 1$.
2. $\mathbb{P}$ sayılabilir toplamsaldır.
3. Her $A \subseteq [0, 1)$ ve her $r \in [0, 1)$ için $\mathbb{P}(A_r) = \mathbb{P}(A)$.
:::

::: proof
Böyle bir $\mathbb{P}$ olduğunu varsayalım ve $V$ bir Vitali kümesi olsun. $r_1, r_2, r_3, \ldots$, $[0, 1)$ içindeki rasyonellerin tekrarsız bir listesi olsun. $V_{r_1}, V_{r_2}, \ldots$ döndürülmüş kümelerinin ikişerli ayrık olduğunu ve birleşimlerinin $[0, 1)$ olduğunu göstereceğiz.

Ayrık. $r, s \in [0, 1)$ rasyonelleri için $y \in V_r \cap V_s$ olsun. O zaman $v, w \in V$ ve $k, m \in \{0, 1\}$ için $y = v + r - k = w + s - m$ olur. Yani $v - w = s - r + k - m$ rasyoneldir ve $v$ ile $w$ aynı sınıftadır. $V$ kümesinin her sınıfta tek bir noktası vardır, bu yüzden $v = w$ olur. O zaman $r - k = s - m$ olur. $r$ ve $s$ $[0, 1)$ içinde olduğundan $r - s = k - m$ farkı $(-1, 1)$ aralığındadır ve bir tam sayıdır, yani 0'dır ve $r = s$ olur.

Birleşim. $y \in [0, 1)$ olsun ve $v$, $V$'nin $y$ sınıfındaki noktası olsun. O zaman $q = y - v$ rasyoneldir ve $(-1, 1)$ aralığındadır. $q \ge 0$ ise $q \in [0, 1)$ için $y = v + q$ olur, yani $y \in V_q$. $q < 0$ ise $q + 1 \in [0, 1)$ için $y = v + (q + 1) - 1$ olur, yani $y \in V_{q + 1}$.

Şimdi sayılabilir toplamsallık ve 3. özellik şunu verir:
$$ 1 = \mathbb{P}([0, 1)) = \sum_{k=1}^{\infty} \mathbb{P}(V_{r_k}) = \sum_{k=1}^{\infty} \mathbb{P}(V) . $$
$\mathbb{P}(V) = 0$ ise toplam 0'dır. $\mathbb{P}(V) > 0$ ise toplam sonsuzdur. İkisi de 1 değildir, bu yüzden böyle bir $\mathbb{P}$ yoktur.
:::

::: lean thm:no-uniform-all-subsets
:::

Düzgün olasılık, Borel kümelerinde 1'den 3'e kadar olan özellikleri sağlar. Bu yüzden teorem, bir Vitali kümesinin Borel kümesi olmadığını ve düzgün olasılığın $[0, 1)$'in bütün alt kümelerine adil bir biçimde genişletilemeyeceğini gösterir. @sec:ps-axioms içindeki aksiyomların bütün alt kümelerden değil, olayların bir σ-cebirinden söz etmesinin nedeni budur.

::: example ex:ps-vitali-where (İspatın her aksiyomu nerede kullandığı)
İspat sayılabilir toplamsallığı son satırda kullanır. Yalnızca sonlu toplamsallık istersek akıl yürütme çöker, çünkü toplamın sonsuz çoklukta terimi vardır. İspat $V$'yi elde etmek için seçim aksiyomunu kullanır. O olmadan matematik bir Vitali kümesinin var olduğunu ispatlayamaz. İspat ayrıca, Borel kümesi olmayan $V$ kümesi için 3. özelliği kullanır.
:::

Örnek olmayan bir durum: $\mathbb{Q} \cap [0, 1)$ kümesi bir Vitali kümesi değildir. O, tek bir sınıfın tamamıdır, yani o sınıfta sonsuz çoklukta noktası vardır ve diğer sınıflarda hiç noktası yoktur. @fig:ps-vitali içinde o ilk satırdır, bir Vitali kümesinin ise her satırda tek bir noktası vardır.

::: pitfall pit:ps-vitali-meaning (Ölçülebilir olmamak, olasılığın 0 olması demek değildir)
Bir Vitali kümesinin olasılığı 0 değildir ve başka bir olasılığı da yoktur: o bir olay değildir. Uygulamada böyle kümelerle hiç karşılaşılmaz, çünkü aralıklar, limitler ve sayılabilir işlemlerle tarif edebildiğimiz her küme bir Borel kümesidir. Buradan çıkan ders hesapla değil, çerçeveyle ilgilidir: bir model hangi kümelerin olay olduğunu söylemelidir.
:::

::: check chk:ps-vitali
1. $\frac{1}{3}$ ve $\frac{5}{6}$ aynı sınıfta mı? $\sqrt2 - 1$ ve $\sqrt2 - \frac54$ aynı sınıfta mı?
2. İspatta, $V$'nin her sınıftan en çok bir noktası olduğunu nerede, en az bir noktası olduğunu nerede kullanıyoruz?
3. $[0.7, 0.9)$ aralığını $r = 0.25$ kadar döndürün. Hangi kümeyi elde edersiniz ve uzunluğu nedir?
:::
