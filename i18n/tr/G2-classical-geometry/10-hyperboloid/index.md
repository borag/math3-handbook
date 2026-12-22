---
title: Hiperboloit modeli ve Lorentz grubu
source: content/G2-classical-geometry/10-hyperboloid/index.md
source_hash: "e8b90fed"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 7'deki birim küre, $\mathbb{R}^3$'ün $x_1^2 + x_2^2 + x_3^2 = 1$ eşitliğini sağlayan $x$ vektörlerinin kümesidir. Bir işareti değiştirin ve onun yerine $x_1^2 + x_2^2 - x_3^2 = -1$ denklemini çözün. Çözümler iki kanatlı bir hiperboloit oluşturur; bunun üst kanadı @fig:hyb-opening içindeki resimde görülüyor. Bu kanat üzerinde, bir doğruya bir noktadan birçok paralel çizilebilen bir düzlem kuracağız.

::: figure fig:hyb-opening {fig=g2-hyb-opening width=0.8}
$x_1^2 + x_2^2 - x_3^2 = -1$ hiperboloidinin üst kanadı, $x_1^2 + x_2^2 = x_3^2$ ışık konisinin içinde. $PQR$ üçgeninin kenarları, küresel bir üçgenin kenarlarının küreden kesilmesi gibi, $0$ noktasından geçen düzlemlerle kanattan kesilir.
:::

Bu kuruluş küreyi örnek alır. $x_1 y_1 + x_2 y_2 - x_3 y_3$ Lorentz formu standart iç çarpımın yerini alır, doğrular $0$ noktasından geçen düzlemlerle kesilir ve hareketler formu koruyan matrislerdir. Bu durumda Bölüm 7'deki ispatların çoğu, $\cos$ ve $\sin$ yerine $\cosh$ ve $\sinh$ ile yeniden işe yarar.

Sonuç, $\mathbf{H}^2$ hiperbolik düzlemidir. Bu düzlem, Playfair aksiyomu dışında bir Hilbert düzleminin bütün aksiyomlarını sağlar; bu yüzden paralellik aksiyomu ötekilerden çıkmaz. Her üçgenin açı toplamı $\pi$'den küçüktür. Sonda, Bölüm 11 ve 12'nin yeniden kullanacağı bir Go paketi yazarız.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- hiperboloit modelinde Lorentz formuyla, uzaklıklarla ve doğrularla hesap yapmak;
- bir matrisin $\mathrm{O}^+(2,1)$ içinde olup olmadığını test etmek ve bu matrislerin $\mathbf{H}^2$'nin izometrileri olduğunu ispatlamak;
- her izometriyi en çok üç yansımanın çarpımı olarak yazmak ve onu izine göre sınıflandırmak;
- bir hiperbolik üçgeni çözmek ve açı toplamının $\pi$'den küçük olduğunu ispatlamak;
- bir noktadan geçip verilen bir doğruyu kesmeyen doğruları bulmak ve paralellik açısını hesaplamak;
- paralellik aksiyomunun bir Hilbert düzleminin öteki aksiyomlarından neden bağımsız olduğunu açıklamak.

## Ön koşullar

A2'den simetrik çift doğrusal formlar (@def:form-bilinear), imza (@def:form-signature) ve Sylvester'in eylemsizlik yasası (@thm:form-sylvester) gerekir. A1'den vektörel çarpım (@def:cross-product) ve ortogonal matrisler (@def:orthogonal-matrix) gerekir. N1'den $\cosh$ ve $\sinh$ (@def:cosh, @def:sinh), A3'ten de grup etkileri (@def:act-action) gerekir. Bölüm 1'den bir Hilbert düzleminin aksiyomları (@def:hax-hilbert-plane) gerekir. Bölüm 7 bütün bu bölüm için örnektir; özellikle @sec:sph-isometries ve @sec:sph-trigonometry kısımları.
