---
title: Notlar
source: content/N10-dynamical-systems/08-symbolic-dynamics/notes.md
source_hash: "d341db37"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Hadamard, 1898'de negatif eğrilikli yüzeylerin geodeziklerini inceledi [@hadamard1898]. Böyle bir yüzeyi parçalara ayırdı ve bir geodeziği, geçtiği parçaların listesiyle betimledi. Farklı geodeziklerin listeleri farklıdır ve olası listeler, komşu semboller üzerine konan kurallarla betimlenebilir. Bu, bir dinamik sistemin dizilerle ilk kodlanışıdır.

Morse ve Hedlund yöntemi bir çalışma alanı hâline getirdi ve ona adını verdi [@morse1938]. 1938 tarihli makaleleri, sembol dizilerini kendi başlarına inceler: tekrarlayan diziler, Morse dizisi ve bir dizinin içerdiği $n$ uzunluğundaki blokların sayısı. Hedlund'un 1969 tarihli makalesi [@hedlund1969], $\Sigma_N$ üzerinde kaydırmayla değişmeli olan sürekli dönüşümleri betimler. Bunların her biri bir kayan blok kodudur ve görüntünün her sembolünü, sınırlı bir sembol penceresinden hesaplar. Parry, sonlu tipte bir alt kaydırma üzerinde en büyük entropili ölçüyü buldu. Bu ölçü bugün onun adıyla anılır [@parry1964].

Artin ve Mazur, 1965'te bir dönüşümün zeta fonksiyonunu tanımladı [@artin1965]. Kompakt bir manifoldun difeomorfizmalarından oluşan yoğun bir küme için $N_n$ sayılarının en çok üstel olarak büyüdüğünü ispatladılar. Böylece @eq:symb-zeta serisinin yakınsaklık yarıçapı pozitiftir; Artin ve Mazur fonksiyonun ne zaman rasyonel olduğunu sordular. Bowen ve Lanford, fonksiyonun sonlu tipte alt kaydırmalar için rasyonel olduğunu, ama her alt kaydırma için rasyonel olmadığını ispatladı [@bowen1970].

Adler ve Weiss, kedi dönüşümlerinin Markov bölüntülerini buldu [@adler1970]. Bunları, simidin aynı entropiye sahip böyle iki dönüşümünün, ölçü koruyan dönüşümler olarak izomorf olduğunu göstermek için kullandılar. Sonra Sinai ve Bowen, geniş hiperbolik dönüşüm sınıfları için Markov bölüntüleri kurdu ve böylece sonlu tipte alt kaydırmalar bu dönüşümlerin modelleri oldu. Lind ve Marcus'un kitabı [@lind1995], kaydırmalar teorisini ve onun verilerin kodlanmasında kullanımını kapsar.

## Buradan nereye

Bölüm 9, Smale'in at nalı dönüşümü ve Hénon dönüşümü içinde iki yönlü kaydırmayı bulur. Bunu, @sec:symb-logistic içinde kullanılan türden bir kodlamayla iki yönde yapar. Bölüm 10, kaosu @thm:symb-shift içinde ispatlanan kaydırma özellikleriyle tanımlar ve @thm:symb-growth içindeki $\log \lambda$ değerine topolojik entropi der. Bölüm 7'nin yoğurma dizileri, hiçbir noktanın kaçmadığı $\mu \le 4$ için lojistik dönüşümün kritik noktasının güzergâhlarıdır.

## Başka kitaplar

[@lind1995, Bölüm 1 ile 4 arası], bu bölümün düzeyinde kaydırma uzaylarını, sonlu tipte alt kaydırmaları ve çizgelerini, Perron ve Frobenius teoremini ve entropiyi ele alır. Sonraki bölümleri alt kaydırmaların sınıflandırılmasını ve zeta fonksiyonunu ele alır. [@devaney2003, Bölüm 1], kaydırmayı, ikinci dereceden ailenin $4$'ün ötesindeki kodlamasını ve sonlu tipte alt kaydırmaları çok sayıda alıştırmayla verir.

Mathlib'de kaydırmalar üzerine genel bir teori vardır [@mathlib2026]. `SymbolicDynamics.FullShift` içinde bir konfigürasyon, bir monoidden bir alfabeye giden `G → A` dönüşümüdür ve `shift g x`, `fun h => x (g + h)` konfigürasyonudur. `G = ℕ` ile bu, tek yönlü diziler üzerinde $\sigma^g$ olur, `G = ℤ` ile ise iki yönlü kaydırma olur. `cylinder U x` kümesi, sonlu bir `U` kümesi üzerindeki değerleri sabitler ve `isOpen_cylinder` ile `isClosed_cylinder`, @prop:symb-cylinders içindeki gibidir. Bir `Subshift A G`, bütün kaydırmalar altında değişmeyen kapalı bir kümedir. `forbidden F` kümesi, bir örüntü kümesinden kaçınan konfigürasyonları tutar. `Subshift.ofForbidden` kurucusu, @def:symb-sft içindeki $X_F$ alt kaydırmasını verir. `AddAction.IsTopologicallyTransitive`, bir etki için @def:symb-transitive içindeki geçişliliktir. `cantorSet`, ortadaki üçte birlerle kurulan Cantor kümesidir ve `isClosed_cantorSet` ile `isCompact_cantorSet` onunla birlikte gelir. @exr:symb-lean, `Matrix.trace` kullanır.
