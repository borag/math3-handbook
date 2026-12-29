---
title: "Tauber teoremleri: Hardy-Littlewood ve Wiener"
source: content/N23-special-functions-asymptotics-approximation/04-tauberian-theorems/index.md
source_hash: "8acecef6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir ortalama, oluştuğu değerleri gizler. Belli bir türden bütün ortalamaları bildiğimizi varsayın. Değerlerin büyüklüğünü bulabilir miyiz? En ünlü durum asal sayılar hakkındadır. $n$, bir $p$ asal sayısının $k \ge 1$ olan bir $p^k$ kuvvetiyse $\Lambda(n) = \ln p$, bütün öbür $n$'ler için $\Lambda(n) = 0$ olsun. $\psi(x) = \sum_{n \le x} \Lambda(n)$ olsun. Her tam sayı asalların bir çarpımıdır ve bu, $\psi$'nin bir ortalaması için kesin bir formül verir:
$$ \frac1x \sum_{n \le x} \psi \Big( \frac xn \Big) = \frac{\ln \lfloor x \rfloor !}{x} = \ln x - 1 + O \Big( \frac{\ln 2x}{x} \Big) , \qquad x \ge 1 . $$ {#eq:taub-factorial-mean}
Demek ki ortalama küçük bir hatayla bilinir. Bundan $\psi(x)/x \to 1$ çıkar mı? @fig:taub-primes bunu düşündürür. $\psi(x)/x$ eğrisi hızla 1 yakınına yerleşir. $\pi(x)$, $x$'e kadar olan asalların sayısı olmak üzere, $\pi(x) \ln x / x$ eğrisi ise $x = 10^6$ için hâlâ 1.084'tedir.

::: figure fig:taub-primes {fig=n23-taub-primes width=0.85}
$10 \le x \le 10^6$ için, $x$'in logaritmik ölçeğinde $\psi(x)/x$ (koyu) ve $\pi(x) \ln x/x$ (açık renk) oranları. Kesikli doğrunun yüksekliği 1'dir. $x = 10^6$'da değerler $0.9996$ ve $1.0845$'tir.
:::

Bir ortalamadan değerlere geri dönen bir teoreme, Alfred Tauber'in adıyla, Tauber teoremi denir. Böyle bir teorem ek bir koşul olmadan yanlıştır. $\psi$ için koşul, $\psi$'nin hiç azalmamasıdır. Bir $\sum a_n$ serisi için olağan koşul, $n a_n$'nin bir alt sınırının olmasıdır.

Bu bölümün iki ana teoremi vardır. Hardy ve Littlewood'un teoremi, bir kuvvet serisinin 1'deki limitinden serinin toplamına gider. Wiener teoremi çekirdekli bütün ortalamaları birden ele alır ve koşulu, çekirdeğin Fourier dönüşümü hakkındadır: dönüşümün hiç sıfırı yoktur. Wiener teoremini en baştan, Fourier dönüşümlerinin bir bölmesiyle ispatlarız. Ardından $\psi$'nin yukarıdaki ortalaması asal sayı teoremini verir. İspat, zeta fonksiyonu üzerine iki olguyu kullanır. Zeta fonksiyonu $\operatorname{Re} s = 1$ doğrusunun yakınında, 1'deki basit bir kutup dışında holomorftur ve bu doğru üzerinde sıfırı yoktur.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- Abel ortalamalarından ya da aritmetik ortalamalardan yakınsaklığa geri dönmenizi hangi koşulun sağladığını söylemek ve koşulsuz bir örnek vermek;
- Hardy ve Littlewood'un teoremini Karamata'nın polinomlarıyla ispatlamak;
- kompakt bir aralıkta sıfırı olmayan bir Fourier dönüşümüne, $L^1(\mathbb{R})$ içinde kalarak bölmek;
- bir ortalamayı $k * h$ evrişimi olarak yazmak ve çekirdeğinin dönüşümünün sıfırı olup olmadığını test etmek;
- yavaş azalan fonksiyonlar için Wiener teoremini ve onun Pitt biçimini kullanmak;
- asal sayı teoremini $\ln \lfloor x \rfloor !$'in büyüklüğünden ve $\zeta(1 + it) \ne 0$'dan ispatlamak;
- aritmetik fonksiyonların ortalama değerlerini bir Dirichlet serisinin kutbundan bulmak.

## Ön koşullar

N1'den kuvvet serileri üzerine Abel teoremi (@thm:abel), Taylor formülü (@thm:taylor-lagrange) ve polinomlarla yaklaşım üzerine Weierstrass teoremi (@thm:weierstrass-approximation) gerekir.

N6'dan yakınsaklık teoremleri (@thm:mct-monotone, @thm:mct-dominated, @prop:mct-series) ile Tonelli ve Fubini teoremleri (@thm:fub-tonelli, @thm:fub-fubini) gerekir. $L^1(\mathbb{R})$ üzerine bazı olgular da gerekir: ötelemeler süreklidir (@prop:lsp-translation), bir evrişim $\lVert f * g \rVert_1 \le \lVert f \rVert_1 \lVert g \rVert_1$ eşitsizliğini sağlar (@prop:lsp-young-convolution), basamak fonksiyonları yoğundur (@thm:lsp-dense) ve uzay tamdır (@thm:lsp-riesz-fischer). Yakınsaklık teoremlerini karmaşık değerli fonksiyonlar için, gerçek kısma ve sanal kısma bakarak kullanırız.

N8'den [[abel-mean|Abel ortalamaları]] (@def:fejr-abel-mean) ve [[cesaro-mean|Cesàro ortalamaları]] (@def:fejr-cesaro-mean) gerekir. Ayrıca $L^1(\mathbb{R})$ üzerinde [[fourier-transform|Fourier dönüşümü]] gerekir: kurallar (@prop:ftr-rules), bir evrişimin dönüşümü (@thm:ftr-convolution), [[riemann-lebesgue-lemma|Riemann-Lebesgue lemması]] (@thm:ftr-riemann-lebesgue) ve ters çevirme (@thm:ftr-inversion, @cor:ftr-injective). N5'ten [[euler-product|Euler çarpımı]] (@thm:gz-euler-product) ve devamı (@thm:gz-zeta-continuation) ile birlikte [[riemann-zeta-function|Riemann zeta fonksiyonu]] ve onun $\operatorname{Re} s = 1$ doğrusu üzerinde sıfırı olmadığını söyleyen teorem (@thm:gz-no-zeros-line) gerekir. Gama fonksiyonunun sıfırı yoktur (@cor:gz-gamma-no-zeros).

Fourier dönüşümümüz $\hat f(\xi) = \int_{\mathbb{R}} f(x) e^{-2\pi i x \xi} \, dx$ ve evrişim $(f * g)(x) = \int_{\mathbb{R}} f(x - y) g(y) \, dy$'dir. $x > 0$ için $\ln x$ doğal logaritmadır ve $\lfloor x \rfloor$, en çok $x$ olan en büyük tam sayıdır. Bu bölümde $\psi$ her zaman $\Lambda(n)$ sayılarının toplamıdır, $\Gamma$'nın logaritmik türevi değildir. $O$ işaretinin altındaki bir sayı, metnin adını verdiği parametrelere bağlı olabilir, başka hiçbir şeye bağlı değildir. Bir yaklaşımın *hatası*, yaklaşık değer eksi kesin değerdir.
