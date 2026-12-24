---
title: Hazır mısınız?
source: content/P8-high-dimensional-probability/00-front/02-p8-are-you-ready.md
source_hash: "ac9e5873"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu test, bu kitabın P3 Olasılık Teorisi ve N7 Fonksiyonel Analiz ciltlerinden ve bunların kapanışındaki A1, N3, N6 ve P1 ciltlerinden kullandığı becerileri kontrol eder. Testte 15 soru vardır. Soruları bir kalem ve bir cep hesap makinesiyle çözün. Çoğu kişinin yaklaşık 60 dakikaya ihtiyacı olur. Cevaplar kitabın sonunda, @sec:p8-answers kısmındadır ve her cevap, beceriyi öğreten kısmın adını verir.

12 veya daha fazla doğru cevabınız varsa Bölüm 1 ile başlayın. Bir soruyu yanlış yaparsanız, bu kitabın o soruyu gerektiren bölümüne gelmeden önce cevabında adı verilen kısmı okuyun. Soru 4, 6, 9 ve 10 Bölüm 1'den itibaren, Soru 5, 8 ve 11 ise Bölüm 2'den itibaren gereklidir. Soru 13 ve 14 Bölüm 3 için, Soru 7 Bölüm 4 için, Soru 15 de Bölüm 5 için gereklidir. Soru 1, 2 ve 3 Bölüm 6 için, Soru 12 ise Bölüm 8 için gereklidir.

## Matrisler ve ağlar

1. $A$, satırları $(3, 0)$ ve $(4, 5)$ olan matris olsun. Tekil değerlerini, operatör normunu ve Frobenius normunu bulun.
2. $A$ ve $B$, $B - A$ pozitif yarı tanımlı olacak şekilde simetrik $n \times n$ matrisler olsun. $A$'nın en büyük özdeğerinin en çok $B$'nin en büyük özdeğeri kadar olduğunu gösterin.
3. $\mathbb{R}^n$'nin birim küresi $S$, neden $S$'nin her noktasının $M$'ye uzaklığı en çok $\frac{1}{2}$ olacak şekilde sonlu bir $M$ kümesi içerir? $f$, $\mathbb{R}^n$ üzerinde, her $x \in M$ için $|f(x)| \le 1$ olan bir doğrusal fonksiyonel olsun. Her $x \in S$ için $|f(x)| \le 2$ olduğunu gösterin.

## İntegraller ve normlar

4. $Y \ge 0$, her $t > 0$ için $\mathbb{P}(Y > t) \le 2e^{-t^2}$ olan bir rastgele değişken olsun. $\mathbb{E}[Y^2]$'yi kuyruğun bir integrali olarak yazın ve $\mathbb{E}[Y^2] \le 2$ olduğunu gösterin.
5. $\mathbb{R}^n$'nin birim yuvarında düzgün dağılımla bir nokta seçiliyor. Bu noktanın küreye uzaklığının $1/n$'den küçük olma olasılığı nedir? $n \to \infty$ için bu olasılığın limiti nedir?
6. $\mathbb{E}[X^4] < \infty$ olsun. $X^2 = |X|^{2/3}\,|X|^{4/3}$ için Hölder eşitsizliğini kullanarak $\mathbb{E}[X^2]^3 \le \mathbb{E}[|X|]^2\,\mathbb{E}[X^4]$ olduğunu gösterin.

## Fonksiyonel analiz

7. $K$, $\mathbb{R}^n$'de kapalı dışbükey bir küme olsun ve $x$, $\langle x, y\rangle \le \sup_{z \in K}\langle z, y\rangle$ eşitsizliğini her $y \in \mathbb{R}^n$ için sağlayan bir nokta olsun. $x \in K$ olduğunu gösterin.
8. $\sum_i |x_i| \le \sqrt{s}\,|x|$ eşitsizliğinin, 0 olmayan en çok $s$ elemanı bulunan her $x \in \mathbb{R}^n$ vektörü için sağlandığını gösterin. $\sum_i |x_i|$ toplamını, $\langle x, y\rangle$'nin bir $y$ vektörleri kümesi üzerindeki en büyük değeri olarak yazın.

## Olasılık

9. Hilesiz bir madenî para 100 kez atılıyor. En az 70 tura gelme olasılığını Chebyshev eşitsizliğiyle ve Hoeffding eşitsizliğiyle üstten sınırlayın.
10. $g$ standart normal bir değişken olsun. $\mathbb{E}[e^{\lambda g}]$'yi bulun ve $\mathbb{P}(g \ge t) \le e^{-t^2/2}$ eşitsizliğini $t \ge 0$ için gösterin. Şimdi $g_1, \ldots, g_{1000}$ standart normal değişkenler olsun; bunların bağımsız olması gerekmez. Bunlardan birinin 5.3'ten büyük olma olasılığının $1/1000$'den küçük olduğunu gösterin.
11. $g$, $\mathbb{R}^n$'de standart bir Gauss vektörü, $U$ bir ortogonal matris, $u$ ve $v$ de iki vektör olsun. $Ug$'nin dağılımı nedir? $\langle g, u\rangle$ ile $\langle g, v\rangle$'nin kovaryansı nedir ve bu iki değişken ne zaman bağımsızdır?
12. $(B_t)$ bir Brown hareketi olsun. $B_t - B_s$'nin $L^2$'deki normunu bulun. $B_1 - B_{1/2}$, $B_{1/2}$'den bağımsız mıdır?
13. $X$ ve $Y$, $\mathbb{E}[Y] = 0$ olmak üzere bağımsız ve integrallenebilir olsun; $\varphi$ de $\mathbb{E}|\varphi(X + Y)| < \infty$ ve $\mathbb{E}|\varphi(X)| < \infty$ olan bir dışbükey fonksiyon olsun. $\mathbb{E}[\varphi(X)] \le \mathbb{E}[\varphi(X + Y)]$ olduğunu gösterin.
14. $10^4$ sayıyı, $10^4$ elemanlı bir kümeden bağımsız ve düzgün dağılımla çekin. $Z$, bunların arasındaki farklı değerlerin sayısı olsun. Bir çekiliş değişirse $Z$ ne kadar değişebilir? $|Z - \mathbb{E}[Z]| \ge 400$ olma olasılığını üstten sınırlayın.
15. $S_n$, $n$ tane bağımsız rastgele işaretin toplamı olsun. $\mathbb{E}[f(S_n/\sqrt{n})]$'nin limiti, sınırlı ve sürekli bir $f$ fonksiyonu için nedir? $f(x) = x^2$ fonksiyonu sınırlı değildir. Bu fonksiyon için limit nedir ve bu neden teoremin doğrudan bir sonucu değildir?
