---
title: Fonksiyonların limitleri ve süreklilik
source: content/N1-calculus/05-continuity/index.md
source_hash: "a67a35e3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Okulda limit, sayıyı formülde yerine koyarak, formül $0/0$ verdiğinde ise önce sadeleştirerek bulunur. Sürekli bir fonksiyon, grafiği kalemi kaldırmadan çizilen fonksiyondur. İki kural da okuldaki fonksiyonlar için işe yarar, başka fonksiyonlar için ise ikisi de bozulur. @fig:cont-failures, bu kuralların başa çıkamadığı üç fonksiyonu gösteriyor: biri sıçramalı, biri delikli, biri de gittikçe hızlanarak salınan bir fonksiyon.

::: figure fig:cont-failures {fig=n1-continuity-failures width=1}
Bir noktada süreksiz olmanın üç yolu. (a) Bir sıçrama: iki tek yönlü limit vardır ve birbirinden farklıdır; süslü parantez sıçramayı gösterir. (b) Kaldırılabilir bir süreksizlik: limit vardır ama değer başka bir yerdedir. (c) Bir salınım: $\sin(1/x)$ (Bölüm 16 $\sin$ fonksiyonunu tanımlar), 0 yakınında $-1$ ile 1 arasında gittikçe sıklaşan bir biçimde salınır ve 0'da tek yönlü limiti yoktur.
:::

Bu bölüm, bir fonksiyonun limitini Bölüm 2'deki dizinin limiti gibi $\varepsilon$ ve $\delta$ ile tanımlar. Önce bir resim gelir: grafiğin bir noktası çevresinde bir kutu. Kutunun yüksekliği değerler üzerindeki tolerans, genişliği ise girdiler üzerindeki toleranstır. Sonra dizisel ölçüt yeni limitleri eskilerine bağlar ve dizilerin toplamları, çarpımları ve oranları için kurallar yeni bir emek gerektirmeden aktarılır. Limitler elde olunca süreklilik kısa bir tanımdır. Sürekli fonksiyonlar arasında bütün polinomlar, polinomların oranları, kökler ve bunların bileşkeleri vardır. Bölüm, bir fonksiyonun sürekli olmamasının yollarıyla ve tanımı test eden bir fonksiyon galerisiyle sona erer. Ardından Bölüm 6, bir aralık üzerindeki sürekliliğin ne verdiğini ispatlar: ara değer teoremini ve uç değer teoremini.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir polinomun ya da rasyonel bir fonksiyonun verilen bir limite sahip olduğunu, her $\varepsilon$'u bir $\delta$'ya çevirerek tanımdan ispatlamak;
- tek yönlü limitleri ve sonsuzda limitleri hesaplamak, bir limitin var olmadığını iki diziyle göstermek;
- dizilerle ilgili olguları fonksiyonlarla ilgili olgulara aktarmak için dizisel ölçütü kullanmak;
- sürekli fonksiyonların toplamının, çarpımının, oranının ve bileşkesinin sürekli olduğunu ispatlamak;
- bir süreksizliği sıçrama, kaldırılabilir süreksizlik ya da esaslı süreksizlik olarak sınıflandırmak ve monoton bir fonksiyonun süreksizliklerinin yalnızca sıçrama olduğunu ispatlamak;
- Dirichlet fonksiyonunun, Thomae fonksiyonunun ve $x \sin(1/x)$ fonksiyonunun nerede sürekli olduğunu açıklamak.

## Ön koşullar

Bölüm 2'den şunlara ihtiyacınız var: $\varepsilon$ ve $N$ ile dizinin limiti (@def:sequence-limit), limitin tekliği (@thm:limit-unique), toplamın, çarpımın ve oranın limiti için kurallar (@thm:limit-algebra) ve sıkıştırma teoremi (@thm:squeeze). Bölüm 1'den supremuma (@def:reals-supremum), rasyonel sayıların yoğunluğuna (@thm:reals-rationals-dense) ve $|x + y| \le |x| + |y|$ üçgen eşitsizliğine (@thm:reals-triangle) ihtiyacınız var. Bir ispat, F1, Bölüm 10'dan $\mathbb{Q}$'nun sayılabilir olduğunu kullanır. $\sin$ ve $\sqrt{\phantom{x}}$ fonksiyonları örneklerde görünür; Bölüm 16 $\sin$ fonksiyonunu tanımlar, Bölüm 1 ise kareköklerin var olduğunu ispatlar (@thm:reals-nth-root).
