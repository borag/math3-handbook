---
title: Aritmetik fonksiyonlar
source: content/T1-elementary-number-theory/05-arithmetic-functions/index.md
source_hash: "62b5c330"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir sayının kaç böleni vardır? 97 asalının iki böleni, 96'nın on iki böleni vardır, 60'ın da on iki böleni vardır. @fig:arf-opening, $n \leq 100$ için $\tau(n)$ sayısını gösteriyor. Çubuklar belli bir kural olmadan sıçrıyor. Ama bu sayı, $n$'nin çarpanlarına ayrılmasından kolayca hesaplanır ve $n \leq x$ üzerindeki ortalaması $\log x$ gibi büyür.

::: figure fig:arf-opening {fig=t1-arf-opening width=0.9}
$n \leq 100$ için bölen sayısı $\tau(n)$. Asallar için $\tau(n) = 2$ olur. Turuncu çubuklar rekorlardır: kendinden küçük her sayıdan daha çok böleni olan $n$ değerleri $1, 2, 4, 6, 12, 24, 36, 48, 60$.
:::

$\tau(n)$, bölenlerin toplamı $\sigma(n)$ ve Euler'in $\varphi(n)$ fonksiyonu gibi fonksiyonlar aritmetik fonksiyonlardır. Yararlı olanların çoğu çarpımsaldır: asal kuvvetlerindeki değerleri onları belirler. Bu bölüm bu fonksiyonları tek bir araçla inceler: Dirichlet evrişimi. Bu araç bölenler üzerindeki toplamları fonksiyonların çarpımına çevirir ve tersi Möbius fonksiyonu $\mu$'dür. Onunla çift mükemmel sayılar için Öklid ile Euler'in formülünü ispatlarız, $p$ modülünde her dereceden indirgenemez polinomları sayarız ve $n \leq x$ için $\tau(n)$ ile $\varphi(n)$ toplamlarını tahmin ederiz.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $\tau$, $\sigma$, $\varphi$, $\mu$, $\omega$, $\Omega$, $\lambda$ ve $\Lambda$ değerlerini $n$'nin çarpanlarına ayrılmasından hesaplamak;
- bir fonksiyonun çarpımsal mı yoksa tam çarpımsal mı olduğunu söylemek ve asal kuvvetlerindeki değerleri kullanmak;
- bir çift sayının ancak ve ancak $2^p - 1$ asal olmak üzere $2^{p-1}(2^p - 1)$ biçimindeyse mükemmel olduğunu ispatlamak;
- Dirichlet çarpımlarını ve terslerini hesaplamak, bölenler üzerindeki bir toplamı Möbius fonksiyonuyla tersine çevirmek;
- dönme simetrisi olmayan kolyeleri ve $p$ modülünde $n$. dereceden indirgenemez polinomları saymak;
- $n \leq x$ için $\tau(n)$ ve $\varphi(n)$ toplamlarını açık sabitlerle sınırlamak ve iki rastgele tam sayının neden $6/\pi^2$ olasılığıyla aralarında asal olduğunu açıklamak.

## Ön koşullar

F1'den [[divides|bölünebilirlik]], [[prime|asallar]], @prop:pc-divisors içindeki bölenlerle birlikte [[fundamental-theorem-of-arithmetic|aritmetiğin temel teoremi]], [[coprime|aralarında asal]] sayılar ve @prop:pc-phi-multiplicative ile birlikte [[euler-phi|Euler phi fonksiyonu]] gerekir. Bölüm 2'den $\sum_{d \mid n} \varphi(d) = n$ toplamı (@thm:ord-sum-phi) gerekir. @sec:arf-averages, $1/t$ integralini, $\sum 1/n^2 = \pi^2/6$ serisini ve mutlak yakınsak serilerin çarpımlarını kullanır. Bunlar okul ve N1 bilgileridir; her birini kullandığımız yerde belirtiriz.
