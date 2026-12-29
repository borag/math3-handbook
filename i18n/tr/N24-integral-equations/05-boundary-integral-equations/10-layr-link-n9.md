---
title: "Bağlantı: potansiyel teorisi ve dalgalar"
source: content/N24-integral-equations/05-boundary-integral-equations/10-layr-link-n9.md
source_hash: "16d4d699"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Burada tabaka potansiyellerinin kısmi diferansiyel denklemler teorisinin başka bölümleriyle buluştuğu üç yer var. Sonraki hiçbir şey bunlara bağlı değildir.

## Green fonksiyonu {#sec:layr-link-green link=N9}

N9, Dirichlet problemini @def:pgn-green içindeki $G(x, y) = \Phi(y - x) - h_x(y)$ Green fonksiyonuyla çözer. Sabit $x \in \Omega$ için $h_x$ fonksiyonu $\Omega$'da harmoniktir ve sınırdaki değerleri $\Phi(\cdot - x)$'tir. Bir yuvar için bir formül vardır. Başka bölgeler için artık bir integral denklemimiz ve onunla birlikte bir programımız var: $(K - \frac12)\varphi = \Phi(\cdot - x)$'i çözün ve $h_x = D\varphi$ koyun.

Bir tek tabaka daha fazlasını söyler. $y \in \Gamma$ için $k_x(y) = \frac{\partial \Phi(x - y)}{\partial n(y)}$ olsun ve $\omega_x \in C(\Gamma)$, aşağıdaki denklemin çözümü olsun:
$$ \big( K' - \tfrac12 \big) \, \omega_x = k_x . $$ {#eq:layr-link-sweep}
$v = S_0\omega_x - \Phi(\cdot - x)$ olsun. @eq:layr-single-jump gereğince $v$'nin dışarıdan normal türevi 0'dır. @eq:layr-link-sweep denkleminin $\Gamma$ üzerindeki integrali $-\int_\Gamma \omega_x \, ds = -1$ verir. Demek ki $\omega_x$'in toplam yükü 1'dir ve $v$ sonsuzda 0'a yakınsar. @lem:layr-parallel gereğince $\Omega'$'da $v = 0$'dır. Bu, $\Gamma$ üzerindeki $\omega_x$ yükünün dışarıdaki potansiyelinin, $x$'teki bir birim yükünkiyle aynı olması demektir. $\Gamma$ üzerinde de $S_0\omega_x = \Phi(\cdot - x)$'tir, dolayısıyla $\Omega$'da $h_x = S_0\omega_x$'tir. $f$ sınır değerleri için çözüm şudur:
$$ u(x) = \int_\Gamma k_x \, \big( K - \tfrac12 \big)^{-1} f \, ds = \int_\Gamma \omega_x \, f \, ds , $$
çünkü $K'$, $K$'nin devrik operatörüdür. Demek ki Poisson çekirdeği bir disk için ne ise $\omega_x$ de $\Omega$ için odur. $\omega_x \, ds$ ölçüsü, $\Omega$'nın $x$'ten görülen [harmonik ölçü]{.idx}südür.

Denge yoğunluğunun dış bölge için anlamı aynıdır. @eq:layr-exterior-limit gereğince dışarıdaki sınırlı çözümün sonsuzdaki değeri $\int_\Gamma f \psi_0 \, ds$'dir. Demek ki $\psi_0 \, ds$, $\Omega'$'nın sonsuzdan görülen harmonik ölçüsüdür.

## Perron yöntemi {#sec:layr-link-perron link=N9}

N9'da bir varlık teoremi daha vardır. Perron yöntemi çözümü, verilerin altındaki bütün alt harmonik fonksiyonların supremumu olarak kurar (@thm:pgn-perron). @thm:pgn-regular gereğince, her sınır noktasında $\Omega$'nın dışında bir yuvar varsa sınır değerleri doğrudur. @lem:layr-tube içindeki madde 4 gereğince $C^2$ sınıfından bir eğrinin iki tarafında da böyle diskler vardır. Demek ki bizim bölgelerimiz için iki teorem de geçerlidir.

Verdikleri şeyler farklıdır. Perron yöntemi normal vektör ve bağlantılı bir tümleyen gerektirmez ve bir bariyerle, köşeleri ve delikleri olan birçok bölge için çalışır. Ama büyük bir ailenin supremumu bir hesap yöntemi değildir. İntegral denklemi, eğriliği olan bir sınır gerektirir. Karşılığında çözüm için bir formül, küçük boyutlu bir doğrusal sistem, aynı matrisle dış problemi ve Neumann problemini verir. Sınırı düzensiz olan bölgelerde hiç normal vektör yoktur, ama Perron'un çözümü vardır ve harmonik ölçü de vardır. Planlanan Harmonik Ölçü ve Doğrultulabilirlik cildi, bu ölçünün uzunluğa göre hâlâ bir yoğunluğunun ne zaman olduğunu sorar.

N9, bölgenin dışında duran yüklerle de hesap yapar (@alg:pgn-charges). Onun matrisinin sütunları neredeyse bağımlıdır. @alg:layr-dirichlet içindeki matris ise tersi sınırlı olan, ikinci türden bir operatöre yakındır. İki yöntem de sınırın yakınında doğruluğunu aynı nedenle, dar bir tepesi olan bir çekirdek yüzünden yitirir (@pit:pgn-near-boundary).

## Dalgalar ve sahte rezonanslar {#sec:layr-link-waves link=N11}

$\mathbb{R}^3$'te tek frekanslı bir dalga, bir $k > 0$ sayısıyla $-\Delta u - k^2 u = 0$ Helmholtz denklemini sağlar (@def:pfs-helmholtz). Dışarı giden temel çözümü $E_k(x) = \frac{e^{ik|x|}}{4\pi|x|}$'tir (@prop:pfs-helmholtz). $E_k(x) - \frac{1}{4\pi|x|}$'in gradyanı sınırlıdır. Demek ki $\Phi$ yerine $E_k$ ile alınan $S_k$ ve $D_k$ potansiyellerinin sıçramaları @thm:layr-surface içindekilerle aynıdır. Bir dalga bir $\Omega$ cismine çarparsa, dışarıda, dışarı giden bir çözümle Dirichlet problemini çözmek gerekir. Her $k > 0$ için tam olarak bir çözümü vardır. $u = D_k\varphi$ ile denklem şudur:
$$ \big( K_k + \tfrac12 \big) \varphi = f . $$ {#eq:layr-link-helmholtz}

Bu denklem bazı $k$'ler için bozulur. @prop:eei-neumann gereğince, $\Omega$'da $-\Delta w = k^2 w$ ve $\Gamma$ üzerinde $\partial_n w = 0$ olan sonsuz sayıda $\mu = k^2 > 0$ sayısı ve $w \ne 0$ fonksiyonu vardır. $\Gamma$, $w$ fonksiyonu $\Gamma$'ya kadar $C^1$ sınıfından olacak kadar pürüzsüz olsun. Green temsili $w$ için $E_k$ ile geçerlidir, çünkü ispatı yalnızca iki fonksiyonun aynı denklemi sağlamasını kullanır. Demek ki $\Omega$'da $D_kw = -w$ ve $\Omega'$'da $D_kw = 0$'dır. İkinci ifade ve sıçrama bağıntısı, $\varphi = w|_\Gamma$'nın $f = 0$ ile @eq:layr-link-helmholtz denklemini çözdüğünü söyler. Ve $\varphi$ 0 değildir, çünkü öyle olsaydı $w = -D_k\varphi = 0$ olurdu.

Demek ki *iç* Neumann probleminin frekanslarında *dış* Dirichlet probleminin denklemi bozulur; oysa dış problemin orada bir rezonansı yoktur. Bunlar [sahte rezonanslar]{.idx}dır. Birim yuvar için, $\tan k = k$ olan $w = \frac{\sin k|x|}{|x|}$ fonksiyonları bunların bir kısmını verir ve bu $k$'lerin en küçüğü $4.4934$'tür. Böyle bir sayıya yakın $k$ için bir programın matrisi neredeyse tekildir.

Brakhage ve Werner 1965'te bir çare buldular [@brakhagewerner1965]. Bir $\eta \ne 0$ gerçek sayısıyla iki potansiyelin bir toplamını, $u = D_k\varphi - i\eta \, S_k\varphi$'yi alırlar. O zaman denklem
$$ \big( K_k + \tfrac12 - i\eta \, S_k \big) \varphi = f , $$
olur ve her $k > 0$ için tam olarak bir çözümü vardır. @thm:layr-exterior içinde aynı güçlüğün küçük bir durumuyla karşılaşmıştık. Orada $K + \frac12$'nin sıfır uzayı, $\mu = 0$ ile iç Neumann probleminden gelen sabitlerdir ve fazladan bir terim onu onarır. Planlanan Elektromanyetik Dalgalar ve Fotonik cildi, aynı güçlüğün geri geldiği Maxwell denklemlerini ele alır.
