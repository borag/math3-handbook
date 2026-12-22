---
title: "Çekilip bırakılan bir tel"
source: content/N9-partial-differential-equations/06-wave-equation/01-pwv-opening.md
source_hash: "6fad9bcd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Denklem

Bir tel, $\tau$ gerilimi altında $x$ ekseni boyunca uzanıyor ve birim uzunluk başına kütlesi $\rho$'dur. $u(x, t)$, eksene dik yöndeki yer değiştirmesi olsun. $x$'in sağındaki parça, telin yönünde $\tau$ kuvvetiyle çeker. Küçük eğimler için bu kuvvetin eksene dik bileşeni yaklaşık olarak $\tau u_x$'tir. Bir $[x, x + \ell]$ parçasının kütlesi $\rho\ell$'dir ve Newton yasası şunu verir:
$$ \rho \ell \, u_{tt} \approx \tau u_x(x + \ell, t) - \tau u_x(x, t) . $$
$\ell$'ye bölün ve $\ell \to 0$ olsun. Sonuç, @eq:pcl-wave içindeki gibi, bir boyutta dalga denklemidir:
$$ u_{tt} = c^2 u_{xx} , \qquad c = \sqrt{\tau / \rho} . $$ {#eq:pwv-string}
$\tau/\rho$ oranının birimi $\mathrm{m^2/s^2}$'dir, dolayısıyla $c$ bir hızdır.

Denklemde $t$'ye göre iki türev vardır. Bu yüzden başlangıçta iki fonksiyon veririz, $g$ biçimini ve $h$ hızını:
$$ u(x, 0) = g(x) , \qquad u_t(x, 0) = h(x) . $$ {#eq:pwv-data}
Çekilip bırakılan bir tel için $h = 0$'dır. Bir piyanonun çekici $g = 0$ ve bir noktanın yakınında bir $h$ hızı verir.

## İki çarpan

$u$, $C^2$ sınıfından olsun. $u_{xt}$ ve $u_{tx}$ karışık türevleri eşittir, dolayısıyla şu geçerlidir:
$$ (\partial_t - c \, \partial_x)(\partial_t + c \, \partial_x) u = u_{tt} - c^2 u_{xx} . $$ {#eq:pwv-factors}
Her çarpan bir taşıma operatörüdür. $v_t - cv_x = 0$ denklemi $v$'nin $x + ct = \text{sabit}$ doğruları üzerinde sabit olduğunu, $w_t + cw_x = 0$ ise $w$'nin $x - ct = \text{sabit}$ doğruları üzerinde sabit olduğunu söyler. Demek ki $\mathbb{R}$ üzerinde $C^2$ sınıfından bütün $F$ ve $G$'ler için
$$ u(x, t) = F(x + ct) + G(x - ct) $$ {#eq:pwv-two-waves}
fonksiyonu @eq:pwv-string denklemini çözer. Birinci dalga $c$ hızıyla sola, ikincisi sağa ilerler ve ikisi de biçimini değiştirmez.

::: example ex:pwv-standing (Bir duran dalga)
Birbirine karşı ilerleyen iki eşit dalga, tel boyunca hiçbir şey hareket etmiyormuş gibi görünebilir. Toplam formülü gereğince şu geçerlidir:
$$ \sin k(x + ct) + \sin k(x - ct) = 2 \sin kx \cos kct . $$
$\sin kx = 0$ olan noktalar durgun kalır. Öteki bütün noktalar $\frac{2\pi}{kc}$ periyoduyla salınır. $k = \frac{\pi}{L}$ için $0$ ve $L$ noktaları durgun kalır ve bu, uçları sabit olan $L$ uzunluğundaki bir telin bir hareketidir. Periyodu $\frac{2L}{c}$'dir.

Bir gitarın La telinin en pes tonunun frekansı $110 \, \mathrm{Hz}$'dir ve tel $0.65 \, \mathrm{m}$ uzunluğundadır. Demek ki $c = 2 \cdot 0.65 \cdot 110 = 143$ metre bölü saniyedir.
:::

## Bir olan hız

$n$ boyutta dalga denklemi $u_{tt} = c^2 \Delta u$'dur. Zaman birimini $c = 1$ olacak biçimde seçebiliriz. $s = ct$ ve $v(x, s) = u\big( x, \frac sc \big)$ alın. O zaman $v_s = \frac1c u_t$ ve $v_{ss} = \frac{1}{c^2} u_{tt}$'dir, dolayısıyla şu geçerlidir:
$$ v_{ss} = \Delta v , \qquad v(x, 0) = g(x) , \qquad v_s(x, 0) = \tfrac1c h(x) . $$ {#eq:pwv-scale}
Tersine, @eq:pwv-scale probleminin her $v$ çözümü, hızı $c$ olan denklemin $u(x, t) = v(x, ct)$ çözümünü verir. Demek ki $1$ hızı için bir formül, $c$ hızı için formülü verir: $t$ yerine $ct$, $h$ yerine $\frac hc$ koyun. $1$ boyutta $c$'yi tutarız. $\mathbb{R}^2$ ve $\mathbb{R}^3$ için ispatlarda $c = 1$ alırız.

::: check chk:pwv-opening
1. Bir telin gerilimi dört katına çıkarılıyor. $c$ hızına ne olur, @ex:pwv-standing içindeki duran dalganın periyoduna ne olur?
2. $(x - ct)^3$, $x^2 + c^2t^2$, $\sin x \sin t$ fonksiyonlarının hangileri her $c > 0$ için @eq:pwv-string denklemini çözer?
3. $\mathbb{R}^3$'te $v = s$ fonksiyonu $v_{ss} = \Delta v$'yi, $s = 0$'da $v = 0$ ve $v_s = 1$ ile çözer. Hızı $c$ olan denklemin hangi çözümünü verir ve $h$ nedir?
:::
