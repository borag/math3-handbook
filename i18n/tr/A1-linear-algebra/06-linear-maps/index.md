---
title: Doğrusal dönüşümler
source: content/A1-linear-algebra/06-linear-maps/index.md
source_hash: "b65b289e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kareli bir kâğıda bir yüz çizin ve kâğıdın her noktasına bir matris uygulayın. Kareler paralelkenarlara dönüşür, hepsi aynı biçimdedir ve yüz de onlarla birlikte uzayıp eğilir. @fig:linear-maps-opening sonucu gösteriyor. Izgaranın doğruları düz kalır, paralel doğrular paralel kalır ve orijin olduğu yerde durur. Bölüm 3, bir matrisin toplamları ve katları koruduğu için bu biçimde davrandığını göstermişti. Bu bölüm bu iki kuraldan başlar ve herhangi iki vektör uzayı arasında bu kuralları koruyan her dönüşümü inceler.

::: figure fig:linear-maps-opening {fig=a1-linear-maps-opening width=0.95}
$A = \begin{bmatrix} 1.25 & 0.5 \\ -0.25 & 1 \end{bmatrix}$ matrisiyle verilen doğrusal dönüşümden önce ve sonra bir yüz. (a) Kare ızgara üzerindeki yüz. (b) Yüzün görüntüsü. Her birim kare, $A$'nın $(1.25, -0.25)$ ve $(0.5, 1)$ sütunlarının oluşturduğu paralelkenarın bir kopyasına gider, ızgaranın doğruları düz ve paralel kalır ve orijin yerinden oynamaz.
:::

Bu bölümün dönüşümleri doğrusal dönüşümlerdir. Bunları matrisler verir, polinomların türevi, 0'dan $x$'e integral, bir dizinin kaydırılması ve bir matrisin devriği de verir. Her doğrusal dönüşümün iki alt uzayı vardır: sıfıra gönderdiği vektörlerden oluşan çekirdek ve ulaştığı vektörlerden oluşan görüntü. Rank-sıfırlık teoremi bunların boyutlarını birbirine bağlar. Tabanların seçimi, sonlu boyutlu uzaylar arasındaki her doğrusal dönüşümü bir matrise çevirir. Tabanların değişmesi de matrisi kendisine benzer bir matrise çevirir. Sonda, fazladan bir koordinatla yapılan bir hile, bilgisayar grafiğindeki hareketleri, doğrusal olmayanları bile, matris çarpımlarına dönüştürür.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- vektör uzayları arasındaki bir dönüşümün doğrusal olup olmadığına karar vermek ve polinom, matris ve dizi uzaylarında örnekler vermek;
- bir doğrusal dönüşümün çekirdeğini ve görüntüsünü bulmak ve çekirdekten yola çıkarak dönüşümün bire bir olup olmadığına karar vermek;
- rank-sıfırlık teoremini ifade etmek ve ispatlamak, bir dönüşümün bire bir ya da örten olup olamayacağına karar vermek için kullanmak;
- bir doğrusal dönüşümün matrisini verilen tabanlarda sütun sütun yazmak ve bir bileşkenin matrisini bulmak;
- bir uzayın tabanını değiştirmek ve bir operatörün yeni $P^{-1}AP$ matrisini hesaplamak;
- hangi uzayların izomorf olduğunu söylemek ve yedi denk önermeli tersinir matris teoremini kullanmak;
- ötelemeleri, bir nokta etrafındaki dönmeleri ve bir kameranın perspektif izdüşümünü homojen koordinatlarda matris olarak yazmak.

## Ön koşullar

Bölüm 3'teki [[matrix|matrisleri]] dönüşüm olarak, [[matrix-product|çarpımı]] bileşke olarak ve [[inverse-matrix|tersi]] bilmeniz gerekir. Bölüm 4'ten [[vector-space|vektör uzaylarını]], özellikle $\mathbb{R}^n$'yi, $\mathcal{P}_n$ polinom uzaylarını ve $\mathbb{R}^{m \times n}$ matris uzaylarını, [[subspace|alt uzayları]] ve bir matrisin [[column-space|sütun uzayını]] ve [[null-space|sıfır uzayını]] bilmeniz gerekir. Bölüm 5'ten [[basis|tabanları]], [[dimension|boyutu]] ve [[coordinate-vector|koordinat vektörlerini]] bilmeniz gerekir. [[function>|Fonksiyonlar]] için bire bir ve örten sözcükleri, ispatlar üzerine yazılmış eşlik eden ciltten gelir ve bu bölüm bunları gerektiği yerde hatırlatır.
