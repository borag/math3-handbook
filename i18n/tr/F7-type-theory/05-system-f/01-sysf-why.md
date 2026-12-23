---
title: "Her tip için tek bir program"
source: content/F7-type-theory/05-system-f/01-sysf-why.md
source_hash: "b279e8f4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Basit tipli λ-hesabında bir terimin tipleri terimin içine yazılır. $o$ atomu üzerindeki birim fonksiyon $\lambda x{:}o.x$ terimidir ve tipi $o \to o$'dur. $o \to o$ üzerindeki birim fonksiyon ise $\lambda x{:}o \to o.x$ olan başka bir terimdir. Bileşke, bir ikilinin bileşenlerinin yerini değiştirme ve listeler üzerindeki her fonksiyon, her tip için ayrı bir kopya olarak bulunur ve kopyalar yalnızca etiketleriyle ayrılır. Hesaplama her kopyada aynıdır: tipler silindikten sonra bütün birim fonksiyonlar $\lambda x.x$ olur.

Lean böyle çalışmaz. Kütüphanesindeki birim fonksiyon bir kez tanımlanır: `def id {α : Sort u} (a : α) : α := a`. `id 3`, `id true` ve `id id` ifadelerinin hepsi tip denetiminden geçer. `α` tipi `id` fonksiyonunun bir argümanıdır. Süslü parantez içinde yazılır, çünkü Lean onu öbür argümandan bulur.

F sistemi, tip argümanını hesabın bir parçası yapar. Bir tip $X$ gibi bir değişken olabilir, bir terim argüman olarak bir tip alabilir ve bu $\Lambda X.M$ ile yazılır, bir terim de bir tipe uygulanabilir ve bu $M\,[A]$ ile yazılır. Birim fonksiyon şudur:
$$ \mathrm{id} = \Lambda X.\lambda x{:}X.x \quad\text{tipi:}\quad \forall X.X \to X, $$
ve $\mathrm{id}\,[A]$, her $A$ tipinin $\lambda x{:}A.x$ birim fonksiyonudur. $\forall X.X \to X$ tipi şunu söyler: her $X$ tipi için, $X$'ten $X$'e bir fonksiyon.

Bileşke de bu türden tek bir terimdir:
$$ \begin{aligned} \mathrm{comp} &= \Lambda X.\Lambda Y.\Lambda Z.\lambda g{:}Y \to Z.\lambda f{:}X \to Y.\lambda x{:}X.g\,(f\,x) \\ &:\ \forall X.\forall Y.\forall Z.(Y \to Z) \to (X \to Y) \to X \to Z. \end{aligned} $$
F sisteminde bir terimin tipi, terimin ne yaptığı hakkında çok şey söyler, çünkü terim her tipte aynı biçimde çalışmak zorundadır. @sec:sysf-parametricity bunu kesin hâle getirir.

Girard bu hesabı 1972'de ikinci mertebeden mantığın ispat terimleri sistemi olarak buldu ve ona F sistemi adını verdi [@girard1972]. Reynolds onu 1974'te çok biçimli λ-hesabı olarak, yani tek bir programın birçok tipe hizmet ettiği bir dil olarak buldu [@reynolds1974]. Bunlar Bölüm 3'teki Curry-Howard eşlemesinin iki yüzüdür ve bu bölüm ikisini de kullanır.
