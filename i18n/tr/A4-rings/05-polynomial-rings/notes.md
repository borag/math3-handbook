---
title: Notlar
source: content/A4-rings/05-polynomial-rings/notes.md
source_hash: "90af5874"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Tam sayı katsayılı polinomlar ve bunların denklikleri, Gauss'un *Disquisitiones Arithmeticae* adlı eserinin ikinci kısmını doldurur [@gauss1801]. 42. maddede şunu ispatlar: rasyonel katsayılı iki monik polinomun ikisi de tam sayı katsayılı değilse, çarpımları da tam sayı katsayılı değildir. Gauss lemmasının @exr:pring-gauss-art42 ile verilen biçimi budur. 43. maddede, bir asal modülünde $m$ dereceli bir denkliğin en çok $m$ kökü olduğunu ispatlar ve bu teoremi Lagrange'a atfeder. İspat, @thm:pring-roots ile verilen ispattır ve denkliklerle yazılmıştır.

Lemmanın içeriği keyfî bir UFD üzerinde veren modern biçimi, yirminci yüzyılın soyut halkalarıyla birlikte ortaya çıktı. $R$ bir UFD ise $R[x]$ de bir UFD'dir. Dolayısıyla $\mathbb{Z}[x_1, \dots, x_n]$ ve $F[x_1, \dots, x_n]$ halkalarında tek türlü çarpanlama vardır. Bu teorem artık ders kitaplarında standart bir sonuçtur [@dummitfoote2004, Kısım 9.3].

## Buradan nereye

Bölüm 6, $\mathbb{Z}$ üzerindeki polinomların indirgenemezliğini test etmek için Gauss lemmasını kullanır: bir asal modülünde indirgemeyle ve Eisenstein ölçütüyle. Eisenstein ölçütünün ispatı, @sec:pring-gauss-lemma kısmındaki indirgemedir. Bölüm 11, Hilbert taban teoremini ispatlar: $F[x_1, \dots, x_n]$ halkasının her ideali sonlu üreteçlidir, ancak esas olması gerekmez. A5 Galois Teorisi, $\mathbb{Q}$ üzerindeki indirgenemez polinomların köklerini ekler. Gauss lemması, bu teorinin tam sayı katsayılarla çalışmasını ve bu katsayıları asallar modülünde indirgemesini sağlar.

$F[x_1, \dots, x_n]$ halkası cebirsel geometrinin başlangıcıdır. @ex:pring-circle örneğindeki $(x^2 + y^2 - 1)$ gibi asal idealleri eğrileri ve yüzeyleri, $(x - a, y - b)$ biçimindeki maksimal idealleri ise noktaları betimler.

## Başka kitaplar

[@dummitfoote2004, Bölüm 9] aynı konuları kapsar. Kısım 9.1 polinom halkalarını, Kısım 9.2 bir cisim üzerindeki halkaları ele alır. Kısım 9.3 Gauss lemmasını ve UFD teoremini ispatlar, Kısım 9.4 ise indirgenemezlik testlerini verir. Lemmayı aynı yolla, bir asal modülünde indirgemeyle ispatlar.
