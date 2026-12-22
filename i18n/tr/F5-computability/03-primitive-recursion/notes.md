---
title: Notlar
source: content/F5-computability/03-primitive-recursion/notes.md
source_hash: "0bb1ace8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Dedekind 1888'de, doğal sayılar üzerinde bir fonksiyonun, $0$'daki değeri ve bir sonraki değer için bir kural verilerek tanımlanabileceğini ispatladı. Toplamayı, çarpmayı ve kuvvetleri bu yolla tanımladı [@dedekind1888]. Skolem 1923'te doğal sayıların aritmetiğini, bütün sayılar üzerinde niceleyici kullanmadan, bu tür tanımlardan ve tümevarımla ispatlardan kurdu [@skolem1923]. Onun makalesi, bugün ilkel özyinelemeli aritmetik denen alanın başlangıcıdır.

Gödel 1931'de bu sınıfı, biçimsel bir sistemin formüllerini ve ispatlarını numaralamak için kullandı. “$x$, $y$ numaralı formülün bir ispatının numarasıdır” yükleminin bu sınıfta olduğunu gösterdi [@godel1931]. Bu fonksiyonlara özyinelemeli dedi. İlkel özyinelemeli adı sonradan geldi ve onları daha geniş sınıflardan ayırmak için kullanıldı. Bu geniş sınıflardan biri, Bölüm 4'teki μ-özyinelemeli fonksiyonlardır.

Ackermann, Hilbert'in aritmetiğin temelleri programı üzerinde çalışırken 1928'de üç argümanlı bir fonksiyon verdi. Bu fonksiyonun ilk düzeyleri toplama, çarpma ve kuvvetlerdir. Ackermann, fonksiyonun sınıf için fazla hızlı büyüdüğünü ispatladı [@ackermann1928]. Péter onu 1935'te iç içe bir özyinelemeyle tanımlanan iki argümanlı bir fonksiyona dönüştürdü ve sınıfın dışında kaldığını hem büyümesiyle hem de bir köşegen yöntemi ile gösterdi [@peter1935]. Robinson 1948'de, çoğu kitabın kullandığı @def:prec-ackermann tanımındaki basit biçimi verdi [@robinson1948].

Meyer ve Ritchie 1967'de LOOP programlarını tanımladı [@meyer1967]. @thm:prec-loop teoremini ispatladılar ve ilkel özyinelemeli fonksiyonları döngülerin derinliğine göre bir hiyerarşide sıraladılar. Bu hiyerarşide derinlik, hem değerlerin büyümesini hem de bir çalışmanın süresini sınırlar.

## Buradan nereye

Bölüm 4, bu bölümün kurallarına sınırsız bir arama ekler ve kısmi olan μ-özyinelemeli fonksiyonları elde eder. Sonra bunların, yazmaç programlarının hesapladığı fonksiyonlar olduğunu ispatlar. O bölümün normal biçim teoremi, bir çalışmanın adımlarının ilkel özyinelemeli bir yüklem olduğunu kullanır ve bu, @prop:prec-coding önermesine dayanır. Bölüm 6, evrensel bir program kurar. Bu, @sec:prec-diagonal kısmındaki köşegen yönteminden çıkış yoludur. Bölüm 9, Gödel'in teoremini ispatlar ve “$x$, $y$'nin bir ispatını kodlar” demek için @sec:prec-predicates kısmındaki ilkel özyinelemeli yüklemleri kullanır. D12'deki birleştir-bul analizi bir Ackermann fonksiyonunun tersini kullanır ve @sec:prec-ackermann bu fonksiyonu $A$ ile karşılaştırır.

## Başka kitaplar

[@cutland1980, Bölüm 2], @thm:prec-computable teoreminin yaptığı gibi, ilkel özyinelemeli fonksiyonların sınırsız yazmaç makineleriyle hesaplanabildiğini ispatlar. Mathlib, `ℕ → ℕ` fonksiyonları için `Nat.Primrec` tanımını verir. Burada birden fazla argüman bir eşleme ile kodlanır. Kodlaması olan türler arasındaki fonksiyonlar için de `Primrec` tanımını verir [@mathlib2026]. `Nat.Primrec'.prim_iff`, argüman vektörleri kullanan ve @def:prec-primitive-recursive tanımına yakın olan bir sürümün aynı fonksiyonları verdiğini gösterir. `PrimrecPred`, @def:prec-bounded-minimization tanımındaki ilkel özyinelemeli yüklemdir. `Mathlib/Computability/Ackermann.lean` dosyası `ack` fonksiyonunu @eq:prec-ackermann denklemleriyle tanımlar, @thm:prec-ackermann-dominates teoreminin tek argümanlı biçimi olan `exists_lt_ack_of_nat_primrec` sonucunu ispatlar ve `not_primrec₂_ack` ile `computable₂_ack` sonuçlarını çıkarır: $A$ hesaplanabilirdir ve ilkel özyinelemeli değildir.
