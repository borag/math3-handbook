---
title: Cebirsel kapanış ve aşkınlık tabanları
source: content/A5-galois-theory/11-algebraic-closure/index.md
source_hash: "000efbd7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbb{C}$ üzerindeki her polinomun $\mathbb{C}$ içinde bir kökü vardır. Bu bölüm aynı özelliği herhangi bir $K$ cismi üzerinde arar. $K$ üzerinde cebirsel olan ve içinde her polinomun bir kökü bulunan bir $\overline{K}$ cismi kurar. Sonra $\overline{K}$ cisminin $K$ üzerinde bir izomorfizma farkıyla tek olduğunu gösterir. $\mathbb{Q}$ için cevap cebirsel sayıların $\overline{\mathbb{Q}}$ cismidir, $\mathbb{F}_p$ için ise $\mathbb{F}_{p^{n!}}$ sonlu cisimlerinin birleşimidir.

$\overline{\mathbb{Q}}$ cismi sayılabilirdir, $\mathbb{R}$ ise değildir. Bu yüzden gerçek sayıların çoğu cebirsel değildir. @fig:aclo-opening içindeki resim, derecesi en çok 3 olan ve katsayılarının mutlak değeri en çok 2 olan tam sayı katsayılı polinomların gerçek köklerini gösterir. Bu köklerin sayısı 187'dir. $\sum_k 10^{-k!} = 0.110001000\dots$ sayısı paydaları küçük kesirlere, hiçbir cebirsel sayının olamayacağı kadar yakındır. Liouville 1844'te bunu kullanarak aşkın olduğu ispatlanan ilk sayıları verdi.

::: figure fig:aclo-opening {fig=a5-aclo-opening width=0.95}
Derecesi en çok 3 olan ve her katsayısı $\{-2, \dots, 2\}$ kümesinde olan tam sayı katsayılı polinomların 187 gerçek kökü. Hepsi $-3$ ile $3$ arasındadır. Her işaretin yüksekliği, kökün $\mathbb{Q}$ üzerindeki derecesidir. Liouville'in $\sum_k 10^{-k!}$ sayısı, $e$ ve $\pi$ işaretlenmiştir. Üçü de aşkındır.
:::

Bölümün ikinci yarısı bir genişlemenin cebirsellikten ne kadar uzak olduğunu ölçer. $t_1, \dots, t_n$ elemanları, $K(x_1, \dots, x_n)$ cisminin değişkenleri gibi hiçbir polinom denklemini sağlamadığında cebirsel bağımsızdır. Bu tür elemanların maksimal bir kümesi bir aşkınlık tabanıdır ve bütün aşkınlık tabanlarının büyüklüğü aynıdır: aşkınlık derecesi. İspatlar A1'deki doğrusal cebiri izler; “germesinde” yerine “üzerinde cebirsel” gelir. Bölüm Lüroth teoremiyle biter: $K$ ile $K(t)$ arasında kalan ve ikisinden de farklı olan her cisim yine $K(u)$ biçimindedir. $x^2 + y^2 = 1$ çemberi, $t = y/(1 + x)$ parametresiyle buna bir örnektir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir cismin cebirsel kapalı olup olmadığına karar vermek ve $\overline{\mathbb{Q}}$ cisminin cebirsel kapalı olduğunu ispatlamak;
- herhangi bir cismin cebirsel kapanışını Artin'in yapısıyla kurmak ve bir gömmeyi Zorn lemmasıyla ona genişletmek;
- $\mathbb{F}_p$ cisminin cebirsel kapanışını sonlu cisimlerin birleşimi olarak tanımlamak;
- cebirsel sayıların sayılabilir olduğunu ispatlamak ve aşkın sayıların var olduğu sonucuna varmak;
- Liouville teoremini ispatlamak ve $\sum_k 10^{-k!}$ sayısının aşkın olduğunu göstermek;
- elemanları cebirsel bağımsızlık için test etmek, $\mathbb{Q}(x, y, \sqrt{x^2 + y^2})$ gibi bir cismin aşkınlık tabanını ve aşkınlık derecesini bulmak;
- bir aşkınlık derecesini bir Jacobi matrisinin rankından hesaplamak;
- $K(t)$ cisminin bir alt cisminin üretecini bulmak ve çemberi rasyonel fonksiyonlarla parametrelemek.

## Ön koşullar

Bölüm 1'den [[algebraic-element|cebirsel]] ve [[transcendental-element|aşkın elemanlar]] (@def:fext-algebraic), rasyonel fonksiyonların $K(t)$ cismi (@prop:fext-transcendental), [[algebraic-number|cebirsel sayılar]] (@ex:fext-algebraic-numbers) ve cebirsel elemanlar hakkındaki iki teorem (@thm:fext-algebraic-subfield, @thm:fext-algebraic-tower) gerekir. Bölüm 2'den [[splitting-field|parçalanma cisimleri]] ve bir izomorfizmanın $K(\alpha)$ cismine genişletilmesi (@thm:splf-extension) gerekir. Bölüm 5'ten bir [[finite-field|sonlu cismin]] alt cisimleri (@thm:ffld-subfields) gerekir. Bölüm 6'dan cebirin temel teoremi (@thm:ftgt-fta) gerekir. A4'ten [[maximal-ideal|maksimal idealler]] (@prop:rquo-maximal-exists), [[multivariate-polynomial-ring|çok değişkenli polinom halkaları]] ve [[gauss-lemma|Gauss lemması]] (@thm:pring-gauss-lemma) gerekir. A2'den [[zorns-lemma|Zorn lemması]] (@thm:fld-zorn), A1'den [[linear-independence|doğrusal bağımsızlık]] ve değişim lemması (@thm:exchange) gerekir. F1'den [[countable-set|sayılabilir]] ve [[uncountable-set|sayılamaz kümeler]] (@prop:card-countable-union, @thm:cantor-diagonal) gerekir.
