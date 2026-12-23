---
title: Tait yöntemi
source: content/F7-type-theory/02-simple-types/06-stlc-tait.md
source_hash: "aef9b378"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım, her adımda hangi redeks indirgenirse indirgensin, tipli bir terimin her indirgemesinin durduğunu ispatlar. @sec:stlc-weak içindeki ispat bunu vermez, çünkü tek bir stratejiyi izler. Yöntem Tait'in yöntemidir: her tip için bir terim kümesi tanımlanır, yani o tipin indirgenebilir terimleri. Sonra bu terimlerin güçlü normalleşen olduğu ve her tipli terimin indirgenebilir olduğu ispatlanır. Kısım, bir plan ve özelliklerin bir tablosuyla başlar.

Bu kısımdaki terimler saf λ-terimleridir ve tipleme Curry biçimindedir. Church biçimindeki bir terimin bir indirgemesi, silmesinin bir indirgemesine adım adım karşılık gelir. Bu yüzden sonuçlar Church biçimindeki terimler için de geçerlidir. SN, güçlü normalleşen saf terimlerin kümesidir. $M \in \mathrm{SN}$ için $\nu(M)$, $M$'nin en uzun indirgemesinin uzunluğudur (@def:ulc-normalizing).

## Terimler üzerinde tümevarım neden başarısız olur

Her tipli terimin SN içinde olduğunu terim üzerinde tümevarımla ispatlamaya çalışırsak uygulamada takılırız. $M$ ve $N$ SN içindeyse $M N$ SN içinde olmak zorunda değildir: $\lambda x.x x$ normal biçimdedir ve $(\lambda x.x x)(\lambda x.x x) = \Omega$ teriminin normal biçimi yoktur. Tipleme tümevarıma girmelidir ve fonksiyon tipli bir terim hakkında yalnızca SN içinde olduğundan daha güçlü bir şey söylemelidir. Terimin, doğru tipte güçlü normalleşen bir argümana uygulandığında güçlü normalleşen bir terim verdiğini söylemelidir. Tait'in fikri, bunu tip üzerinde tümevarımla verilen bir tanım hâline getirmektir.

::: definition def:stlc-reducible (İndirgenebilir terim)
Her $A$ tipi için, saf terimlerin bir $\mathrm{Red}_A$ kümesini $A$ üzerinde tümevarımla tanımlayın:

1. $A$ bir atom ise $\mathrm{Red}_A = \mathrm{SN}$;
2. $\mathrm{Red}_{A \to B}$, her $N \in \mathrm{Red}_A$ için $M N \in \mathrm{Red}_B$ olan $M$ terimlerinin kümesidir.

$\mathrm{Red}_A$ içindeki bir terime $A$ tipinde **indirgenebilir terim** (reducible term) denir. Bir terim soyutlama değilse, yani değişken ya da uygulama ise nötrdür.
:::

::: lean def:stlc-reducible
:::

$\mathrm{Red}_A$ kümeleri, tipli olsun olmasın saf terimleri içerir. Nötr bir $M$ teriminin şu özelliği vardır: onu bir argümanın önüne koymak yeni bir redeks oluşturmaz. $M$ bir $\lambda$ olmadığından $M N$ teriminin redeksleri, $M$'nin ve $N$'nin redeksleridir.

## Plan

İspatın dört adımı vardır.

1. Her $\mathrm{Red}_A$ kümesinin üç özelliğini $A$ üzerinde tümevarımla ispatlayın (@prop:stlc-reducible-sn). Birincisi, indirgenebilir terimlerin güçlü normalleşen olduğunu söyler. Diğer ikisi, tümevarımın işlemesi için gerekenlerdir.
2. Bir soyutlamanın gövdesi, değişkeninin yerine herhangi bir indirgenebilir terim konulduğunda indirgenebilir oluyorsa soyutlamanın indirgenebilir olduğunu ispatlayın (@lem:stlc-abstraction).
3. Serbest değişkenlerinin yerine indirgenebilir terimler konulmuş bir tipli terimin indirgenebilir olduğunu, tipleme türetimi üzerinde tümevarımla ispatlayın (@thm:stlc-tait). 2. adım, ${\to}\mathrm{I}$ durumudur.
4. Serbest değişkenlerin yerine değişkenlerin kendisini koyun (@thm:stlc-strong-normalization). Değişkenler 1. adım gereğince indirgenebilirdir. Bu yüzden her tipli terim indirgenebilirdir, dolayısıyla güçlü normalleşendir.

Tablo yüklemleri listeler. Her satır tip üzerinde tümevarımla tanımlanır ya da ispatlanır.

| Yüklem | $A$ bir atom için | $A \to B$ için |
| --- | --- | --- |
| $M \in \mathrm{Red}_A$ | $M \in \mathrm{SN}$ | her $N \in \mathrm{Red}_A$ için $M N \in \mathrm{Red}_B$ |
| CR1: $\mathrm{Red}_A \subseteq \mathrm{SN}$ | tanım | $B$ için CR1 ve $A$ için CR3'ten |
| CR2: $\to_\beta$ altında kapalı | SN içindeki bir terimin indirgenmiş terimi SN içindedir | $B$ için CR2'den |
| CR3: tüm tek adımlı indirgenmiş terimleri $\mathrm{Red}_A$ içinde olan nötr bir terim $\mathrm{Red}_A$ içindedir | sonsuz bir indirgeme tek adımlı bir indirgenmiş terimden geçer | $A$ için CR1 ve CR2'den ve $B$ için CR3'ten |

@fig:stlc-reducibility kümeleri çiziyor.

::: figure fig:stlc-reducibility {fig=f7-stlc-reducibility width=1.0}
Üç tipin indirgenebilir terimleri. Her $A$ tipi için dış kutu bütün saf terimlerin kümesidir, orta kutu SN'dir, iç kutu $\mathrm{Red}_A$'dır. $\Omega$ terimi SN'nin dışındadır. $o$ atomu için iç kutu SN'nin tamamıdır. $o \to o$ için daha küçüktür: $\lambda x.x x$ SN içindedir ama $\mathrm{Red}_{o \to o}$ içinde değildir, çünkü SN içindeki $\lambda x.x x$ terimine uygulandığında $\Omega$ verir. $(o \to o) \to o$ için, $\omega = \lambda x.x x$ olmak üzere, $\lambda f.f\,\omega\,\omega$ terimi SN içindedir ama $\mathrm{Red}_{(o \to o) \to o}$ içinde değildir, çünkü $\mathrm{Red}_{o \to o}$ içindeki $\lambda a.a$ terimine uygulandığında $\Omega$'ya indirgenir. Ama $\lambda x.x x$ terimi $\mathrm{Red}_{(o \to o) \to o}$ içindedir, çünkü her $N \in \mathrm{Red}_{o \to o}$ için $N N \in \mathrm{SN}$. $y : o$ değişkeni, $\lambda x.x$ ve $\lambda f.f y$ bu üç tipin tipli terimleridir ve iç kutuların içindedir.
:::

## 1. adım: üç özellik

::: proposition prop:stlc-reducible-sn (İndirgenebilir terimlerin özellikleri)
Her $A$ tipi için:

1. (CR1) $\mathrm{Red}_A \subseteq \mathrm{SN}$.
2. (CR2) $M \in \mathrm{Red}_A$ ve $M \to_\beta M'$ ise $M' \in \mathrm{Red}_A$.
3. (CR3) $M$ nötr ise ve $M \to_\beta M'$ olan her $M'$ $\mathrm{Red}_A$ içindeyse $M \in \mathrm{Red}_A$.

Özel olarak, CR3 gereğince her değişken $\mathrm{Red}_A$ içindedir, çünkü bir değişken nötrdür ve tek adımlı indirgenmiş terimi yoktur.
:::

::: proof
$A$ üzerinde tümevarımla, üç özellik birlikte ispatlanır.

$A$ bir atom olsun, yani $\mathrm{Red}_A = \mathrm{SN}$. CR1 tanım gereğince geçerlidir. CR2 için, $M'$ teriminin sonsuz bir indirgemesi, başına $M \to_\beta M'$ adımı konularak $M$'nin sonsuz bir indirgemesini verirdi. CR3 için, $M$'nin sonsuz bir indirgemesi bir $M \to_\beta M'$ adımıyla başlar ve $M'$ teriminin sonsuz bir indirgemesi olarak sürer. Dolayısıyla böyle her $M'$ SN içindeyse $M$ de SN içindedir.

Tip $A \to B$ olsun ve üç özellik $A$ ve $B$ için bilinsin.

CR1 için $M \in \mathrm{Red}_{A \to B}$ olsun ve $x$ bir değişken olsun. O zaman $A$ için CR3 gereğince $x \in \mathrm{Red}_A$, dolayısıyla $M x \in \mathrm{Red}_B$ ve $B$ için CR1 gereğince $M x \in \mathrm{SN}$. $M \to_\beta M_1 \to_\beta M_2 \to_\beta \cdots$ biçiminde sonsuz bir indirgeme, $M x \to_\beta M_1 x \to_\beta M_2 x \to_\beta \cdots$ sonsuz indirgemesini verirdi. Böyle bir indirgeme yoktur, dolayısıyla $M \in \mathrm{SN}$.

CR2 için $M \in \mathrm{Red}_{A \to B}$, $M \to_\beta M'$ ve $N \in \mathrm{Red}_A$ olsun. O zaman $M N \in \mathrm{Red}_B$ ve $M N \to_\beta M' N$, dolayısıyla $B$ için CR2 gereğince $M' N \in \mathrm{Red}_B$. Yani $M' \in \mathrm{Red}_{A \to B}$.

Fikri taşıyan CR3 için $M$ nötr olsun ve tüm tek adımlı indirgenmiş terimleri $\mathrm{Red}_{A \to B}$ içinde olsun. $N \in \mathrm{Red}_A$ olsun. $M N \in \mathrm{Red}_B$ olduğunu göstermeliyiz. $A$ için CR1 gereğince $N \in \mathrm{SN}$ ve iddiayı $\nu(N)$ üzerinde tümevarımla ispatlarız. $M N$ nötrdür, dolayısıyla $B$ için CR3 gereğince $M N$'nin her tek adımlı indirgenmiş teriminin $\mathrm{Red}_B$ içinde olduğunu göstermek yeter. $M$ bir soyutlama olmadığından $M N$ bir redeks değildir ve $M N$'nin bir adımı ya $M$'nin içinde ya da $N$'nin içinde bir adımdır. $M N \to_\beta M' N$ adımı, varsayım gereğince $M' \in \mathrm{Red}_{A \to B}$ verir, dolayısıyla $M' N \in \mathrm{Red}_B$. $M N \to_\beta M N'$ adımı, $A$ için CR2 gereğince $N' \in \mathrm{Red}_A$ verir ve $\nu(N') < \nu(N)$, dolayısıyla tümevarım hipotezi gereğince $M N' \in \mathrm{Red}_B$.
:::

::: lean prop:stlc-reducible-sn
:::

Nötr terimlere CR3'te ihtiyaç duyulur. $M$ bir $\lambda x.P$ soyutlaması olsaydı, $M N$'nin kökte $(\lambda x.P) N \to_\beta P[x := N]$ adımı olurdu. Bu adım $M$ ya da $N$ içinde bir adım değildir. $M$'nin indirgenmiş terimleri üzerindeki varsayım bu adım hakkında bir şey söylemezdi. 2. adım bu durumu ele alır.

## 2. adım: soyutlamalar

Bu adım, yerine koyma ve indirgeme hakkında bir olgu kullanır.

::: lemma lem:stlc-subst-step (Yerine koyma adımları korur)
$P \to_\beta P'$ ise her $N$ terimi ve $x$ değişkeni için $P[x := N] \to_\beta P'[x := N]$.
:::

::: proof
$\to_\beta$ tanımı üzerinde tümevarımla. Kökteki bir adım için $P = (\lambda y.Q) R$ ve $P' = Q[y := R]$ olsun. Burada $y$, $y \ne x$ ve $y \notin \operatorname{FV}(N)$ olacak biçimde yeniden adlandırılmıştır. O zaman $P[x := N] = (\lambda y.Q[x := N])(R[x := N])$ olur. Bu terim $Q[x := N][y := R[x := N]]$ terimine adım atar ve yerine koyma lemması (@thm:ulc-substitution-lemma) gereğince bu terim $Q[y := R][x := N] = P'[x := N]$'dir. $P$'nin bir parçası içindeki adım, tümevarım hipotezi gereğince $P[x := N]$'nin aynı parçası içinde bir adım olur.
:::

::: lean lem:stlc-subst-step
:::

::: lemma lem:stlc-abstraction (İndirgenebilir soyutlamalar)
Her $N \in \mathrm{Red}_A$ için $P[x := N] \in \mathrm{Red}_B$ ise $\lambda x.P \in \mathrm{Red}_{A \to B}$.
:::

::: proof
$N \in \mathrm{Red}_A$ olsun. $(\lambda x.P) N \in \mathrm{Red}_B$ olduğunu göstermeliyiz. $x$ değişkeni $\mathrm{Red}_A$ içindedir, dolayısıyla $P = P[x := x] \in \mathrm{Red}_B$ ve CR1 gereğince $P \in \mathrm{SN}$. Ayrıca $N \in \mathrm{SN}$. İddiayı, lemmadaki özelliği taşıyan tüm $P$ ve tüm $N \in \mathrm{Red}_A$ için $\nu(P) + \nu(N)$ üzerinde tümevarımla ispatlarız.

$(\lambda x.P) N$ terimi nötrdür, dolayısıyla $B$ için CR3 gereğince tek adımlı indirgenmiş terimlerinin her birinin $\mathrm{Red}_B$ içinde olduğunu göstermek yeter. Üç tür vardır.

1. Kökteki adım $P[x := N]$ verir. Bu terim, $P$'nin özelliği gereğince $\mathrm{Red}_B$ içindedir.
2. $P$ içindeki bir adım, $P \to_\beta P'$ olmak üzere $(\lambda x.P') N$ verir. Her $N'' \in \mathrm{Red}_A$ için @lem:stlc-subst-step gereğince $P[x := N''] \to_\beta P'[x := N'']$, dolayısıyla CR2 gereğince $P'[x := N''] \in \mathrm{Red}_B$. Yani $P'$ lemmadaki özelliği taşır ve $\nu(P') < \nu(P)$. Tümevarım hipotezi $(\lambda x.P') N \in \mathrm{Red}_B$ verir.
3. $N$ içindeki bir adım, $N \to_\beta N'$ olmak üzere $(\lambda x.P) N'$ verir. O zaman CR2 gereğince $N' \in \mathrm{Red}_A$ ve $\nu(N') < \nu(N)$, dolayısıyla tümevarım hipotezi $(\lambda x.P) N' \in \mathrm{Red}_B$ verir.
:::

::: lean lem:stlc-abstraction
:::

## 3. adım: her tipli terim indirgenebilirdir

3\. adımdaki tümevarım, tüm serbest değişkenlerin yerine aynı anda terimler koyar. Farklı $x_1, \dots, x_n$ değişkenleri ve $N_1, \dots, N_n$ terimleri için eşzamanlı yerine koyma $M[x_1 := N_1, \dots, x_n := N_n]$, @def:ulc-substitution tanımındaki kurallarla, tüm değişkenler aynı anda olacak biçimde tanımlanır. Bir $x_i$ değişkeni $N_i$ olur, başka bir değişken olduğu gibi kalır ve uygulama parça parça yapılır. Bir soyutlama için $y$, her $x_i$'den ve her $N_i$'nin serbest değişkenlerinden farklı olacak biçimde yeniden adlandırıldıktan sonra $(\lambda y.P)[x_1 := N_1, \dots, x_n := N_n] = \lambda y.P[x_1 := N_1, \dots, x_n := N_n]$ olur. Listeyi $\vec{x} := \vec{N}$ diye yazın. $y$ bu biçimde yeniden adlandırıldığında, her $N$ terimi için
$$ P[\vec{x} := \vec{N}][y := N] = P[\vec{x} := \vec{N}, y := N] $$ {#eq:stlc-simultaneous}
eşitliği $P$ üzerinde tümevarımla sağlanır. İki taraf da $x_i$ yerine $N_i$, $y$ yerine $N$ koyar. $y$ hiçbir $N_i$ içinde serbest olmadığından ikinci yerine koyma, $N_i$ kopyalarının içinde hiçbir şeyi değiştirmez.

::: theorem thm:stlc-tait (Tipli terimler indirgenebilirdir)
$x_1 : A_1, \dots, x_n : A_n \vdash M : B$ olsun ve $i = 1, \dots, n$ için $N_i \in \mathrm{Red}_{A_i}$ olsun. O zaman $M[x_1 := N_1, \dots, x_n := N_n] \in \mathrm{Red}_B$.
:::

::: proof
$\Gamma = x_1 : A_1, \dots, x_n : A_n$ olmak üzere $\Gamma \vdash M : B$ türetimi üzerinde tümevarımla, tüm $\vec{N}$ listeleri için aynı anda.

Son kural var ise $M = x_i$ ve bir $i$ için $B = A_i$ olur ve $M[\vec{x} := \vec{N}] = N_i \in \mathrm{Red}_{A_i}$.

Son kural ${\to}\mathrm{E}$ ise $M = P Q$ olur ve $\Gamma \vdash P : C \to B$, $\Gamma \vdash Q : C$ sağlanır. Tümevarım hipotezi gereğince $P[\vec{x} := \vec{N}] \in \mathrm{Red}_{C \to B}$ ve $Q[\vec{x} := \vec{N}] \in \mathrm{Red}_C$. Dolayısıyla $\mathrm{Red}_{C \to B}$ tanımı gereğince bunların uygulaması, yani $M[\vec{x} := \vec{N}]$, $\mathrm{Red}_B$ içindedir.

Son kural fikri taşıyan ${\to}\mathrm{I}$ ise $M = \lambda y.P$ ve $B = C \to D$ olur ve $\Gamma, y : C \vdash P : D$ sağlanır. @prop:stlc-weakening ispatındaki gibi $y$'yi terimde ve türetimde yeniden adlandırın. Böylece $y$ her $x_i$'den farklı olur ve hiçbir $N_i$ içinde serbest olmaz. O zaman $M[\vec{x} := \vec{N}] = \lambda y.P[\vec{x} := \vec{N}]$. $N \in \mathrm{Red}_C$ olsun. @eq:stlc-simultaneous eşitliğinden $P[\vec{x} := \vec{N}][y := N] = P[\vec{x} := \vec{N}, y := N]$ ve $\Gamma, y : C \vdash P : D$ türetimi için, $\vec{N}, N$ listesiyle tümevarım hipotezi, bu terimin $\mathrm{Red}_D$ içinde olduğunu söyler. Dolayısıyla @lem:stlc-abstraction gereğince $\lambda y.P[\vec{x} := \vec{N}] \in \mathrm{Red}_{C \to D}$.
:::

::: lean thm:stlc-tait
:::

Tümevarım türetim üzerindedir ve ifade tüm yerine koymalar için aynı anda geçerlidir. Yerine koymanın nedeni budur: yalın “$\Gamma \vdash M : B$ ise $M \in \mathrm{Red}_B$” ifadesiyle ${\to}\mathrm{I}$ durumu $P[y := N] \in \mathrm{Red}_D$ gerektirirdi. Bu, $P$'nin kendisi hakkında değildir ve tümevarım hipotezi uygulanamazdı.

## 4. adım: güçlü normalleşme

::: theorem thm:stlc-strong-normalization (Güçlü normalleşme)
Basit tipli λ-hesabının, Church ya da Curry biçiminde, her tiplenebilir terimi güçlü normalleşendir.
:::

::: proof
$x_1 : A_1, \dots, x_n : A_n \vdash M : B$ olsun. @prop:stlc-reducible-sn gereğince her $x_i$ değişkeni $\mathrm{Red}_{A_i}$ içindedir. Dolayısıyla $N_i = x_i$ ile @thm:stlc-tait, $M = M[x_1 := x_1, \dots, x_n := x_n] \in \mathrm{Red}_B$ verir ve CR1 gereğince $M \in \mathrm{SN}$. Church biçimindeki bir terimin silmesi güçlü normalleşendir ve indirgemelerinin her biri aynı uzunlukta bir indirgemeye silinir, dolayısıyla terim de güçlü normalleşendir.
:::

::: lean thm:stlc-strong-normalization
:::

Zayıf normalleşme (@thm:stlc-weak-normalization) yeniden çıkar ve daha fazlası da çıkar: her strateji normal biçime ulaşır ve Bölüm 1'deki Church-Rosser teoremi gereğince bu aynı normal biçimdir. Dolayısıyla iki tipli terim, ancak ve ancak normal biçimleri aynıysa β-çevrilebilirdir ve bu, ikisini de normalleştirerek karara bağlanabilir. Lean, tanımsal eşitliğini benzer biçimde, daha fazla kuralla, indirgemeyle kontrol eder. Yine de bu kontrol genel olarak bir karar yöntemi değildir ve Bölüm 12 buna geri döner.

`ExampleLongest_typed`, boyutu en çok $10$ olan $6376$ tiplenebilir kapalı terim üzerinde teoremi kontrol eder. Bunların her biri için Bölüm 1'in `Longest` fonksiyonu bütün indirgeme çizgesini tarar ve çizgenin sonlu olduğunu bulur. En büyük $\nu$ değeri $3$'tür ve $\alpha \to \alpha$ tipindeki $\lambda x.(\lambda y.y(y x))(\lambda y.y)$ terimi için ortaya çıkar. Test teoremi bu terimler üzerinde doğrular, ispat ise diğer hepsini kapsar.

Bu yöntem, sonraki normalleşme ispatlarının yöntemidir. Tait onu 1967'de, basit tipli hesaba bir özyineleyici ile doğal sayılar ekleyen Gödel'in T sistemi için ortaya koydu [@tait1967]. Özyineleyiciye neden ihtiyaç olduğunu @sec:stlc-expressive gösterir ve @exr:stlc-tait1967 Tait'in ispatını izler. Girard yöntemi, bir tipin $\forall \alpha.A$ biçiminde nicelenmiş bir tip olabildiği ve tipler üzerindeki tümevarımın olduğu gibi işlemediği F sistemine genişletti. İndirgenebilirlik adayları, $\mathrm{Red}_A$ kümelerinin yerine CR1'den CR3'e kadar olan özellikleri sağlayan tüm kümeleri koyar [@girard1989]. İspatı Bölüm 6 verir. CR1, CR2 ve CR3 özelliklerinin adları Girard'ın anlatımından gelir.

::: check chk:stlc-tait
1. $\lambda x.x$ teriminin $\mathrm{Red}_{o \to o}$ içinde olduğunu, @thm:stlc-tait kullanmadan, tanımdan gösterin.
2. $\lambda x.x x$ terimi $\mathrm{Red}_o$ içinde mi? $\mathrm{Red}_{o \to o}$ içinde mi?
3. $A \to B$ için CR3 ispatında, $A$'nın hangi özelliği $\nu(N)$ üzerinde tümevarımı mümkün kılar ve $A$'nın hangi özelliği $N' \in \mathrm{Red}_A$ sonucunu verir?
:::
