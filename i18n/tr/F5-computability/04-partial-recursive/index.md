---
title: "Kısmi özyinelemeli fonksiyonlar ve Church-Turing tezi"
source: content/F5-computability/04-partial-recursive/index.md
source_hash: "5ebdb9f5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 3 bir dersle bitti: bir algoritmayla listelenebilen tam fonksiyonlardan oluşan bir sınıf, hesaplanabilir bir tam fonksiyonu mutlaka dışarıda bırakır. Bu bölüm çıkış yolunu izler. Bölüm 3'ün kurallarına bir kural daha ekler: sınırsız bir arama, yani $f(x, y) = 0$ olan en küçük $y$. Arama hiç durmayabilir. Bu yüzden verdiği fonksiyonlar, yazmaç programlarının hesapladığı fonksiyonlar gibi kısmidir. Bunlar kısmi özyinelemeli fonksiyonlardır; bunlara μ-özyinelemeli fonksiyonlar da denir.

Ana teorem şunu söyler: kısmi özyinelemeli fonksiyonlar tam da Bölüm 1'deki hesaplanabilir fonksiyonlardır. Bir yön, her özyinelemeli terimi bir yazmaç programına derler. Öbür yön, bir programın her çalışmasını bir sayıyla kodlar ve çalışmayı bir aramayla bulur. Bölüm 2 ile birlikte bu, @fig:murec-opening ile çizilen bir simülasyon çemberini kapatır: yazmaç makineleri, Turing makineleri ve kısmi özyinelemeli fonksiyonlar aynı kısmi fonksiyonları hesaplar. Bölüm 5 çembere λ-hesabını ekler.

::: figure fig:murec-opening {fig=f5-murec-opening width=1.0}
Simülasyon çemberi. Bir modelden diğerine giden ok, ilk modelde hesaplanan her kısmi fonksiyonun ikincisinde de hesaplandığı anlamına gelir. Ok, bunu ispatlayan sonucu adlandırır: Bölüm 2'deki @thm:turm-simulates-regm ve @thm:turm-regm-simulates, bu bölümdeki @thm:murec-recursive-computable ve @thm:murec-normal-form. λ-hesabına giden ve λ-hesabından gelen kesikli oklar Bölüm 5'te ispatlanır.
:::

Bu kadar çok modelin, birbirinden çok farklı biçimlerde tanımlanmış olmasına rağmen uyuşması, Church-Turing tezi için başlıca delildir: Bölüm 1'deki hesaplanabilir fonksiyonlar, tam da bir algoritmanın hesapladığı fonksiyonlardır. Tez bir teorem değildir. Bölüm, tezin neyi ileri sürdüğünü, neyin onu desteklediğini ve cildin geri kalanının onu nasıl kullandığını söyler.

Birinci kısım aramayı, ikinci kısım kısmi özyinelemeli fonksiyonları ve kısmi fonksiyonların bileşkesini alma kurallarını tanımlar. Üçüncü kısım özyinelemeli terimleri yazmaç programlarına derler. Dördüncü kısım bir yazmaç makinesinin konfigürasyonlarını sayılarla kodlar ve bir adımın ilkel özyinelemeli olduğunu ispatlar. Sonra Kleene'nin normal biçim teoremini ispatlar: her hesaplanabilir fonksiyon, sabit bir ilkel özyinelemeli $T$ ve $U$ için $U(\mu s \, T(e, x, s))$ biçimindedir. Beşinci kısım modellerin denkliğini bundan çıkarır, altıncı kısım Church-Turing tezini ifade eder. Yedinci kısım aynı sonuçları Mathlib'de okur. `examples/F5/mu` Go paketi, kısmi özyinelemeli terimleri bir bütçeyle değerlendirir, onları yazmaç programlarına derler ve çalışma kodları üzerinde $T$ ile $U$'yu hesaplar. Böylece bölümdeki sayıları kendiniz kontrol edebilirsiniz.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir minimizasyonu değerlendirmek ve onun ne zaman tanımsız olduğunu söylemek; hem hiçbir $y$ bulunamadığında hem de arama tanımsız bir değerle karşılaştığında;
- bir fonksiyonun kısmi özyinelemeli olduğunu ispatlamak ve kısmi fonksiyonların doğru tanım kümeleriyle bileşkesini almak;
- bir kısmi özyinelemeli terimi bir yazmaç programına derlemek ve her bloğu açıklamak;
- bir yazmaç makinesinin bir konfigürasyonunu ve bütün bir çalışmayı sayılarla kodlamak ve bir çalışmayı Kleene $T$ yüklemiyle kontrol etmek;
- Kleene'nin normal biçim teoremini ispatlamak ve tek bir sınırsız aramanın yeterli olduğu sonucuna varmak;
- yazmaç makinelerinin, Turing makinelerinin ve kısmi özyinelemeli fonksiyonların denkliğini ifade etmek ve modeller arasında geçmek için kullanmak;
- Church-Turing tezini ifade etmek, neyi ileri sürmediğini söylemek ve onu bu cildin kullandığı biçimde kullanmak.

## Ön koşullar

Bölüm 1'den kısmi fonksiyonlara ve $\simeq$ gösterimine (@def:rgm-partial-function), hesaplanabilir fonksiyonlara (@def:rgm-computable), konfigürasyonlara ve çalışmalara (@def:rgm-configuration), makrolara (@prop:rgm-macro) ve programların numaralandırılmasına (@prop:rgm-numbering) ihtiyacınız var. Bölüm 2'den @thm:turm-equivalence gerekir. Bölüm 3'ten ilkel özyinelemeli fonksiyonlar (@def:prec-primitive-recursive), sınırlı minimizasyonlu kapanış kuralları (@thm:prec-closure, @def:prec-bounded-minimization) ve dizilerin kodlanması (@prop:prec-coding) gerekir.
