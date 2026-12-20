---
title: Notlar
source: content/G2-classical-geometry/12-erlangen/notes.md
source_hash: "c1135c27"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Arthur Cayley 1859'da kuantikler üzerine altıncı makalesinde, iki noktanın uzaklığını onların mutlak denen sabit bir konikle çapraz oranı aracılığıyla tanımladı [@cayley1859]. “Metrik geometri, betimsel geometrinin bir parçasıdır” diye yazdı ve eliptik ve Öklid metriklerini bu yolla elde etti. Felix Klein 1871'de, mutlak olarak gerçek bir konik alınınca Lobaçevski ve Bolyai geometrisinin elde edildiğini gördü ve böylece @def:erl-klein-model tanımındaki modeli kurdu [@klein1871].

Klein 1872'de, o sırada 23 yaşındayken, Erlangen'deki fakülteye girişi için bir program yazdı [@klein1872]. Program dönemin geometrilerini gruplarına göre sınıflandırır. Bu gruplar arasında hareketlerin ve benzerliklerin esas grubu, afin ve projektif gruplar, evirtimlerin grubu ve Sophus Lie ile çalışmalarından gelen değme dönüşümleri grupları vardır. Mellen Haskell programı 1893'te İngilizceye çevirdi. Thomas Hawkins, programın ilk yirmi yılında az okunduğunu ve grupların geometride kullanılmasının Klein'a olduğu kadar Lie'ye ve Poincaré'ye de borçlu olduğunu gösterdi [@hawkins1984]. Programın geniş ünü 1890'larda, bir yeni baskı ve birkaç dile çevirilerle geldi.

Élie Cartan spinörler üzerine derslerinde her ortogonal dönüşümün yansımaların çarpımı olduğunu ispatladı [@cartan1938]. Jean Dieudonné karakteristiği $2$'den farklı her cisim üzerindeki formlar için $n$ sınırını ispatladı [@dieudonne1948]. Emil Artin, kitabının III. bölümünde karakteristiği $2$'den farklı her cisim için bir ispat verir [@artin1957]. William Thurston 1982'de üç boyutlu sekiz geometriyi listeledi ve bu liste Klein'ın programını topolojiye taşıdı [@thurston1982].

## Buradan nereye

Bölüm 11 hiperbolik düzleme, $\mathrm{PSL}_2(\mathbb{R})$ grubunun Möbius dönüşümleriyle etki ettiği iki model daha verir: Poincaré diski ve üst yarı düzlem. Klein'ın diliyle dört model tek bir geometridir: gruplar aynı biçimde etki eder. G3 geçişli grubun yerine eğriliği koyar ve bu bölümün uzayları $1$, $0$ ve $-1$ sabit eğrilikli yüzeyler olur. $\mathrm{O}(B)$ grupları ve yansımaları, yansımalarla üretilen sonlu bir grubun aynalarının açılarından okunduğu kök sistemleri ve Coxeter gruplarıyla geri döner.

## Başka kitaplar

Stillwell (2005) düzlemi, küreyi ve hiperbolik düzlemi, bu bölümün ruhuna uygun olarak, izometri grupları aracılığıyla ele alır [@stillwell2005]. Berger (1987) grup etkileriyle açılır ve Klein'ın ruhuna uygun olarak her geometriyi kendi grubuyla birlikte işler [@berger1987]. Ratcliffe (2019) her boyuttaki Öklid, küresel ve hiperbolik uzayları izometri gruplarıyla birlikte 1-3. bölümlerinde yan yana işler [@ratcliffe2019]. Cannon, Floyd, Kenyon ve Parry (1997) Klein modelini öteki modellere giden dönüşümlerle birlikte verir [@cannon1997].

Mathlib, Cartan-Dieudonné teoremini sonlu boyutlu bir $F$ gerçek iç çarpım uzayı için `LinearIsometryEquiv.reflections_generate_dim` olarak ispatlar: her doğrusal izometri en çok $\dim F$ yansımanın çarpımıdır. @thm:erl-homogeneous teoremindeki bire bir örten dönüşümü `MulAction.orbitEquivQuotientStabilizer`, bir vektöre göre yansımaları da `Module.reflection` olarak içerir. Henüz Klein modeli ve Cayley-Klein uzaklığı yoktur [@mathlib2026].
