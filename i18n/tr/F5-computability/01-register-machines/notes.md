---
title: Notlar
source: content/F5-computability/01-register-machines/notes.md
source_hash: "b9952162"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Hilbert ve Ackermann, 1928 tarihli mantık kitaplarında karar problemini ortaya koydu ve ona matematiksel mantığın ana problemi dedi [@hilbert1928]. “Evet” cevabı için bir algoritma yeterdi. “Hayır” cevabı ise bütün algoritmaların bir tanımını gerektirdi. 1936'da Church, λ-hesabı ve özyinelemeli fonksiyonlarla, Turing ise makineleriyle böyle iki tanım verdi ve hiçbir algoritmanın geçerliliğe karar vermediğini ispatladı [@church1936; @turing1937]. Bölüm 2 ile 5 arası onların modellerine geri döner.

Yazmaç makineleri daha sonra, birkaç yazmacı ve koşullu sıçramaları olan 1950'lerin bilgisayarlarına daha yakın bir model olarak geldi. Melzak, Minsky ve Lambek 1961 dolaylarında bu tür makineleri birbirinden bağımsız olarak tanımladı. Minsky bunları Post'un etiket sistemleri üzerindeki çalışmasında kullandı ve iki sayaçlı bir makinenin her Turing makinesini simüle edebileceğini ispatladı [@minsky1961]. Kitabı [@minsky1967], bir ekleyen ve bir çıkaran komutlarıyla çalışan “program makinesini” geniş çevrelere tanıttı. Lambek'in “sonsuz abaküsünde” sayaçlı yerler ve her program için bir diyagram vardır [@lambek1961]. Sistemli anlatımı Shepherdson ve Sturgis yazdı [@shepherdson1963]: sınırsız yazmaç makinesini tanımladılar, komutlarını küçük bir kümeye indirdiler ve makinenin hesapladığı fonksiyonların tam olarak kısmi özyinelemeli fonksiyonlar olduğunu ispatladılar.

Cutland'ın ders kitabı [@cutland1980], hesaplanabilirlik üzerine ilk dersi sınırsız yazmaç makinesi üzerine kurdu. Bu bölümün kısmi fonksiyonlar için kullandığı $f(x) \downarrow$, $f(x) \uparrow$ ve $\simeq$ gösterimi onunkini izler. Öklid algoritması hâlâ kullanılan en eski algoritmadır ve Knuth algoritma anlatımına onunla başlar [@knuth1968, Kısım 1.1].

## Buradan nereye

Bölüm 2 Turing makinelerini tanımlar ve yazmaç programlarını onlara derler. Bölüm 3 ilkel özyinelemeli fonksiyonları tanımlar, Bölüm 4 @exr:rgm-search alıştırmasındaki aramayı ekler ve kısmi özyinelemeli fonksiyonların tam olarak @def:rgm-computable tanımındaki hesaplanabilir fonksiyonlar olduğunu ispatlar. Bölüm 5 λ-hesabıyla hesap yapar. @sec:rgm-counting kısmındaki numaralama, Bölüm 6'da $e$ ve $x$'ten $\varphi_e(x)$ değerini hesaplayan evrensel programa dönüşür ve $d$ köşegen fonksiyonu durma problemi olur. @def:rgm-decidable tanımındaki karar verilebilir kümeler, Bölüm 8'de bir programın üzerinde durduğu kümelerle karşılaşır. Bölüm 14, bu bölümün göz ardı ettiği adımları sayar.

## Başka kitaplar

[@cutland1980, Bölüm 1 ve 2], sınırsız yazmaç makinesini ve hesaplanabilir fonksiyonlarını bu bölümün düzeyinde, programların birleştirilmesi ve alt programlarla birlikte ele alır. [@minsky1967, Bölüm 11 ve 14], yazmaçlı program makinelerini ve bunların Turing makineleriyle denkliğini ele alır. [@shepherdson1963] birincil kaynaktır ve hâlâ rahatça okunur.

Mathlib'de yazmaç makineleri yoktur. Hesaplanabilirliği, $\mathbb{N}$ üzerindeki kısmi özyinelemeli fonksiyonlar olan `Nat.Partrec` ile, bunların programlarının tipi `Nat.Partrec.Code` ile ve değerlendirme `Nat.Partrec.Code.eval` ile tanımlar [@mathlib2026]. `Computable f` ve `Partrec f`, kodlu tipler arasındaki bir fonksiyonun hesaplanabilir olduğunu söyler. `ComputablePred p` ise bir yüklemin @def:rgm-decidable anlamında karar verilebilir olduğunu söyler. Bir $A \rightharpoonup B$ kısmi fonksiyonu `PFun A B` ile gösterilir ve değerleri, tanımsız olabilen değerlerin tipi `Part B` içindedir. Eşleme `Nat.pair` ile, tersi `Nat.unpair` ile ve @exr:rgm-lean alıştırmasındaki `Nat.unpair_pair` ile `Nat.pair_unpair` lemmalarıyla verilir; `Primrec.nat_pair` ise bunun ilkel özyinelemeli olduğunu söyler. Mathlib'in eşlemesi Szudzik'in eşlemesidir, F1'deki $\pi$ eşlemesi değildir. Bu da herhangi bir hesaplanabilir bire bir örten fonksiyonun işe yaradığını gösterir.
