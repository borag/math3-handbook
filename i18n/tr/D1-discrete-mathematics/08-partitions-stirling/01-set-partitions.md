---
title: Küme bölüntüleri ve ikinci tür Stirling sayıları
source: content/D1-discrete-mathematics/08-partitions-stirling/01-set-partitions.md
source_hash: "5dcfaba3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir $A$ kümesinin bölüntüsü, ikişer ikişer ayrık olan ve birleşimi $A$ olan boş olmayan blokların kümesidir (@def:partition). F1 Bölüm 6, $A$'nın bölüntülerinin $A$ üzerindeki denklik bağıntılarıyla aynı şey olduğunu gösterdi (@thm:equivalence-partition). Bu bölümde bölüntüleri sayacağız. Elemanların adları sayım için önemli değildir, bu yüzden $A = [n] = \{1, \dots, n\}$ alırız.

## $k$ bloklu bölüntüler

::: definition def:set-partition ($[n]$'nin $k$ bloklu bölüntüleri)
$n, k \ge 0$ tam sayılar olsun. $[n]$'nin $k$ bloklu bir bölüntüsü, $[n]$'nin tam olarak $k$ bloğu olan bir [[partition|bölüntüsüdür]]. Bölüntüyü çubuklu bir kelime olarak yazarız: her blok elemanlarını artan sırayla sıralar ve bloklar en küçük elemanlarının sırasına göre ardı ardına gelir.
:::

::: lean def:set-partition
:::

Böylece $13|24$, $[4]$'ün iki bloklu $\{\{1, 3\}, \{2, 4\}\}$ bölüntüsüdür ve $1|2|34$ üç bloklu bir bölüntüdür. Bu kurallarla her bölüntünün tek bir kelimesi vardır. $n = 0$ için boş kümenin tek bir bölüntüsü vardır: hiç blok içermeyen boş küme. Bu bölüntünün $k = 0$ bloğu vardır.

::: definition def:stirling-second (İkinci tür Stirling sayıları)
$n, k \ge 0$ tam sayılar olsun. $[n]$'nin $k$ bloklu bölüntülerinin sayısına **ikinci tür Stirling sayısı** (Stirling number of the second kind) denir ve bu sayı $S(n, k)$ ile gösterilir.
:::

::: lean def:stirling-second
:::

İki küme arasındaki birebir eşleme, birinin bölüntülerini blok blok ötekinin bölüntülerine taşır. Bu yüzden $n$ elemanlı her kümenin $k$ bloklu $S(n, k)$ bölüntüsü vardır. Bazı değerler tanımdan hemen çıkar:

- $S(0, 0) = 1$ ve $n \ge 1$ için $S(n, 0) = 0$, çünkü boş olmayan bir küme için en az bir blok gerekir;
- $k > n$ için $S(n, k) = 0$, çünkü her blokta en az bir eleman vardır;
- $n \ge 1$ için $S(n, 1) = 1$ ve $S(n, n) = 1$: bütün elemanları içeren tek blok ya da her biri tek elemanlı $n$ blok.

@fig:ptn-set-partitions içindeki resim $[4]$'ün bölüntülerini listeler ve $S(4, 1), \dots, S(4, 4) = 1, 7, 6, 1$ değerlerini verir. Bölüm 5 şu formülü buldu:
$$ S(n, k) = \frac{1}{k!} \sum_{j=0}^{k} (-1)^j \binom{k}{j} (k - j)^n $$
Bunu örten fonksiyonları sayarak buldu (@prop:ie-stirling-formula). Formülde işaretler ve bir bölme vardır, bu yüzden formül $S(n, k)$'nin negatif olmayan bir tam sayı olduğunu göstermez. Yalnızca toplama kullanan bir indirgeme bağıntısı, hesaplamak için daha iyi bir yol verir.

## İndirgeme bağıntısı

::: theorem thm:stirling-second-recurrence ($S(n, k)$ için indirgeme bağıntısı)
$n, k \ge 1$ olan bütün tam sayılar için şu eşitlik geçerlidir:
$$ S(n, k) = k \, S(n - 1, k) + S(n - 1, k - 1) . $$ {#eq:ptn-second-rule}
:::

::: proof
$[n]$'nin $k$ bloklu bölüntülerini, $n$'yi içeren bloğa göre sınıflara ayırın.

Birinci sınıfta $n$'nin bloğu $\{n\}$'dir. Bu bloğu çıkarın. Geriye $[n - 1]$'in $k - 1$ bloklu bir bölüntüsü kalır. Tersine, $[n - 1]$'in $k - 1$ bloklu bir bölüntüsüne $\{n\}$ bloğunu eklerseniz birinci sınıftan bir bölüntü elde edersiniz. İki fonksiyon birbirini geri alır, bu yüzden birinci sınıfın $S(n - 1, k - 1)$ elemanı vardır.

İkinci sınıfta $n$'nin bloğunda başka elemanlar da vardır. $n$'yi bloğundan çıkarın. Blok boş kalmaz, bu yüzden sonuç $[n - 1]$'in $k$ bloklu bir $\pi$ bölüntüsüdür. Her $\pi$ tam olarak $k$ yolla ortaya çıkar, çünkü $n$, $\pi$'nin $k$ bloğundan herhangi birinde olabilirdi ve bu $k$ yol farklı bölüntüler verir. Böylece ikinci sınıfın $k \, S(n - 1, k)$ elemanı vardır. Toplama ilkesi (@thm:sum-rule) iki sınıfı toplar.
:::

::: lean thm:stirling-second-recurrence
:::

$n = 4$ ve $k = 2$ için ispat şöyle okunur. $\{4\}$ bloğu ile $[3]$'ün tek bloklu bölüntüsü $123|4$ bölüntüsünü verir. $[3]$'ün $1|23$, $12|3$ ve $13|2$ bölüntülerinin her birinde 4'ü iki bloktan birine koyarsanız altı bölüntü daha elde edersiniz. Demek ki $S(4, 2) = 2 \cdot 3 + 1 = 7$.

İndirgeme bağıntısı ile $S(0, 0) = 1$ ve $n \ge 1$ için $S(n, 0) = 0$ değerleri bütün sayıları belirler. Onları, $n$. satırda $S(n, 0), \dots, S(n, n)$ bulunacak biçimde bir üçgene yazın. O zaman, ağırlıklı bir Pascal üçgenindeki gibi, her eleman üstündeki elemanın $k$ katı ile sol üstündeki elemanın toplamıdır. @fig:ptn-stirling-triangle içindeki resim 0 ile 7 arasındaki satırları gösterir.

::: figure fig:ptn-stirling-triangle {fig=d1-stirling-triangle width=0.85}
$n \le 7$ için ikinci tür Stirling sayıları $S(n, k)$. $S(6, 3) = 90$ elemanı, üstündeki iki elemandan gelir: $k = 3$ ile @eq:ptn-second-rule gereğince $3 \cdot 25 + 15 = 90$.
:::

::: example ex:ptn-toys-again (Torbalardaki oyuncaklar)
Bölüm 5, altı farklı oyuncağı üç özdeş torbaya, hiçbir torba boş kalmayacak biçimde, $S(6, 3) = 90$ yolla koydu (@ex:ie-toys). Üçgen aynı sayıyı bölme yapmadan verir: $S(6, 3) = 3 \, S(5, 3) + S(5, 2) = 3 \cdot 25 + 15 = 90$.
:::

İkinci sütunun basit bir biçimi vardır: Bölüm 5'te bulunduğu gibi, $n \ge 1$ için $S(n, 2) = 2^{n-1} - 1$. Kenara bitişik köşegen $S(n, n - 1) = \binom{n}{2}$'dir, çünkü böyle bir bölüntünün iki elemanlı bir bloğu vardır ve diğer bütün blokları tek elemanlıdır.

## Kuvvetler ve azalan faktöriyeller

Bölüm 2, $n$ tam sayıları için $n^{\underline{k}}$ azalan faktöriyelini tanımladı (@def:falling-factorial). Aynı çarpım her $x$ sayısı için anlamlıdır: $x^{\underline{k}} = x (x - 1) \cdots (x - k + 1)$ ve $x^{\underline{0}} = 1$. Bu, $x$'te $k$ dereceli bir polinomdur. İkinci tür Stirling sayıları kuvvetleri azalan faktöriyellere dönüştürür.

::: proposition prop:powers-by-falling-factorials (Kuvvetler azalan faktöriyellerle)
Her $n \ge 0$ tam sayısı ve her $x$ sayısı için şu eşitlik geçerlidir:
$$ x^n = \sum_{k=0}^{n} S(n, k) \, x^{\underline{k}} . $$ {#eq:ptn-powers}
:::

::: proof
Önce $x = m$ pozitif bir tam sayı olsun ve $f \colon [n] \to [m]$ fonksiyonlarını iki yoldan sayın. @thm:count-functions gereğince bunların sayısı $m^n$'dir. Şimdi onları görüntülerinin $k$ büyüklüğüne göre sınıflayın. Böyle bir $f$, $[n]$'nin $k$ bloklu bir bölüntüsünü, yani boş olmayan $f^{-1}(y)$ kümelerini verir. Ayrıca blok kümesinden $[m]$'ye birebir bir fonksiyon verir; bu fonksiyon her bloğu $f$'nin o blokta aldığı ortak değere gönderir. Tersine, $k$ bloklu bir bölüntü ve bloklarından $[m]$'ye birebir bir fonksiyon, görüntüsü $k$ büyüklüğünde tek bir fonksiyon verir. Çarpma ilkesi ve @thm:count-injections gereğince böyle $S(n, k) \, m^{\underline{k}}$ fonksiyon vardır ve toplama ilkesi $x = m$ için @eq:ptn-powers eşitliğini verir.

@eq:ptn-powers eşitliğinin iki tarafı da $x$'te polinomdur. Farkları, kökleri bütün pozitif tam sayılar olan, yani sonsuz kökü bulunan bir polinomdur. Sıfırdan farklı bir polinomun kök sayısı en çok derecesi kadardır, bu yüzden fark sıfır polinomudur.
:::

::: lean prop:powers-by-falling-factorials
:::

$n = 3$ için önerme $x^3 = x + 3 x (x - 1) + x (x - 1) (x - 2)$ der ve bunu açarak kontrol edebilirsiniz. İspatın ikinci kısmının bir adı vardır: polinom argümanı. Polinomlar arasındaki bir özdeşlik, sonsuz çoklukta değer için geçerliyse bütün $x$ için geçerlidir.

Azalan faktöriyelleri toplamak kolaydır. $j^{\underline{k}} = k! \binom{j}{k}$ olduğundan hokey sopası özdeşliği (@thm:hockey-stick) şunu verir:
$$ \sum_{j=0}^{m-1} j^{\underline{k}} = k! \binom{m}{k+1} = \frac{m^{\underline{k+1}}}{k + 1} . $$
@eq:ptn-powers ile birlikte bu, her kuvvetin toplamını verir.

::: example ex:ptn-sum-cubes (Küplerin toplamı)
$n = 3$ ile @eq:ptn-powers gereğince şunu buluruz:
$$ \sum_{j=0}^{m-1} j^3 = \sum_{j=0}^{m-1} \bigl( j^{\underline{1}} + 3 j^{\underline{2}} + j^{\underline{3}} \bigr) = \frac{m^{\underline{2}}}{2} + m^{\underline{3}} + \frac{m^{\underline{4}}}{4} . $$
$m = 4$ için sol taraf $0 + 1 + 8 + 27 = 36$, sağ taraf $6 + 24 + 6 = 36$'dır. Sağ taraf açılınca $\bigl( m (m - 1) / 2 \bigr)^2$ olur.
:::

İspatın ilk kısmı Bölüm 5'teki formülü de açıklar. $[n]$ kümesinden $[k]$ kümesine bir örten fonksiyon, görüntüsü $k$ büyüklüğünde bir fonksiyondur, bu yüzden bunların $S(n, k) \, k^{\underline{k}} = k! \, S(n, k)$ tanesi vardır. @prop:ie-stirling-formula da böyle der.

::: check chk:ptn-set-partitions
1. $S(8, 3)$'ü hesaplamak için @fig:ptn-stirling-triangle içindeki 7. satırı kullanın.
2. $x^4$'ü azalan faktöriyellerin toplamı olarak yazın.
3. Hiçbir grup boş kalmayacak ve gruplara ad verilmeyecek biçimde, 5 kişi kaç yolla iki gruba ayrılabilir?
:::
