---
title: "Başlangıç verilerine bağımlılık ve Grönwall eşitsizliği"
source: content/N4-ordinary-differential-equations/04-dependence/index.md
source_hash: "4009eb30"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir başlangıç durumunun ölçümü hiçbir zaman tam değildir. Bir çözüme güvenmeden önce, başlangıç değeri biraz kaydığında ona ne olduğunu bilmek isteriz. @fig:dep-opening içindeki resim, bir konveksiyon modelinden gelen üç denklemlik bir sistem olan Lorenz denklemleri için cevabı gösterir. İki çözüm, birbirinden $10^{-8}$ uzaktaki noktalardan başlar. $18$ zamanı civarında grafikleri birbirinden ayrılır.

::: figure fig:dep-opening {fig=n4-dep-opening width=0.9}
Lorenz denklemlerinin @eq:dep-lorenz, birbirinden $10^{-8}$ uzaktaki iki başlangıçtan çıkan iki çözümünün birinci koordinatları $x(t)$, $0 \le t \le 30$ için. Yaklaşık $t = 15$ anına kadar iki eğri üst üste durur. Kesikli çizgi, iki çözümün $\mathbb{R}^3$ içindeki uzaklığının ilk kez $1$'e ulaştığı $18.2$ zamanını gösterir. Bundan sonra eğriler birbirinden bağımsız hareket eder.
:::

Bu bölümün teoremleri, resmin bir çelişki olmadığını söyler. Zamanın her sınırlı aralığında çözüm başlangıç değerine sürekli olarak bağlıdır; sağ taraf pürüzsüzse pürüzsüz olarak da bağlıdır. Araç, N1'in teklik için kullandığı Grönwall eşitsizliğidir. Bu eşitsizlik küçük bir farkın ne kadar hızlı büyüyebileceğini bir $e^{L t}$ çarpanıyla sınırlar; farkın uzun süre küçük kaldığını söylemez.

Bölüm sürekli bağımlılığı ispatlar, bir çözümün başlangıç değerine göre türevini doğrusal bir sistemden, yani varyasyonel denklemden bulur ve pürüzsüz bir alanın akışının pürüzsüz olduğunu ispatlar. Liouville formülü bu türevin determinantını, dolayısıyla akış altında hacmin değişimini verir. Aynı tahminler bir sayısal yöntemin hatasını sınırlar ve adımlarını kendisi seçen bir çözücüye götürür. Son kısım Lorenz denklemlerine ve uzun bir hesaplamanın verebileceklerine döner.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- değişken katsayılı Grönwall eşitsizliğini ifade etmek ve ispatlamak, iki çözümün farkını sınırlamak için kullanmak;
- akışın tanım kümesinin açık olduğunu ve akışın sürekli olduğunu ispatlamak;
- bir çözüm boyunca varyasyonel denklemi yazmak ve örneklerde çözmek;
- $C^1$ sınıfından bir alanın akışının $C^1$ sınıfından olduğunu ispatlamak ve bir parametreye göre türevi bulmak;
- bir akışın türevinin determinantını Liouville formülüyle hesaplamak ve bir akışın alanı koruyup korumadığına karar vermek;
- $p$ mertebeli bir tek adımlı yöntemin global hatasının $h^p$ mertebesinde olduğunu ispatlamak ve mertebeyi bir programla ölçmek;
- bir çözücünün hatasını nasıl tahmin ettiğini ve adımlarını nasıl seçtiğini açıklamak ve böyle bir çözücüyü çalıştırmak;
- başlangıç koşullarına hassas bağımlılığı ve bunun uzun bir hesaplama için ne anlama geldiğini açıklamak.

## Ön koşullar

N1'in Bölüm 17'sinden Grönwall eşitsizliğini ve Euler ile Heun yöntemlerini (@thm:gronwall, @alg:euler-method, @alg:heun-method) bilmeniz gerekir. N2'den Jacobi matrisini, zincir kuralını, ortalama değer eşitsizliğini, sürekli kısmi türevleri, diverjansı ve integrallerde değişken değiştirmeyi (@def:jacobian-matrix, @thm:chain-rule-rn, @cor:chain-convex-lipschitz, @thm:c1-implies-differentiable, @def:divergence-plane, @thm:change-of-variables) bilmeniz gerekir. N3'ten verilere sürekli bağımlılığın ilk biçimini (@thm:cmap-dependence) ve normlu uzaylar arasındaki bir dönüşümün türevini (@def:bder-frechet) bilmeniz gerekir. A1'den determinantı ve izi bilmeniz gerekir. Bölüm 1 klasik Runge-Kutta yöntemini (@alg:foe-rk4), Bölüm 2 matris üstelini, Bölüm 3 de maksimal çözümü, akışı ve maksimal bir çözümün her kompakt kümeyi terk ettiğini söyleyen teoremi (@def:exu-flow, @thm:exu-blowup) verdi.
