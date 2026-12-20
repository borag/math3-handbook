---
title: Küresel geometri
source: content/G2-classical-geometry/07-spherical-geometry/index.md
source_hash: "9f17d429"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kuzey kutbundan ekvatora doğru güneye yürüyün ve dik açıyla sola dönün. Ekvatorun dörtte biri boyunca yürüyün, yeniden sola dönün ve kutba geri yürüyün. Yolunuz @fig:sph-opening içindeki üçgendir. Üç açısı da diktir, bu yüzden açı toplamı $3\pi/2$ olur.

::: figure fig:sph-opening {fig=g2-sph-opening width=0.5}
Köşeleri üç pozitif eksen üzerinde olan oktant üçgeni. Her açısı $\pi/2$'dir ve alanı $4\pi/8 = \pi/2$, yani açı toplamı eksi $\pi$'dir.
:::

Gökbilimciler kürenin geometrisini iki bin yıl boyunca kullandı. Bu bölümde onu noktaları, doğruları, uzaklıkları ve hareketleri olan bir geometri olarak ele alacağız. Doğruları büyük çemberlerdir ve herhangi ikisi kesişir, bu yüzden kürede paralel doğru yoktur.

Bütün araçlar $\mathbb{R}^3$ içindeki doğrusal cebirden gelir. İki noktanın uzaklığı aralarındaki açıdır ve hareketler ortogonal matrislerdir. Bir üçgenin alanı açı toplamı eksi $\pi$'dir, bu yüzden açıları aynı olan iki üçgenin büyüklüğü de aynıdır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- kürenin iki noktasının uzaklığını ve bu noktalardan geçen büyük çemberi hesaplamak;
- kürenin her izometrisini bir ortogonal matris olarak ve en çok üç yansımanın çarpımı olarak betimlemek;
- kosinüs ve sinüs teoremleriyle bir küresel üçgeni çözmek ve kutupsal üçgeni kullanmak;
- bir üçgenin alanına ilişkin Girard teoremini ispatlamak ve onu kullanarak Euler formülü $V - E + F = 2$'yi ispatlamak;
- stereografik izdüşümü hesaplamak ve çemberleri çemberlere ya da doğrulara götürdüğünü ve açıları koruduğunu ispatlamak;
- eliptik düzlemde neden paralel doğru olmadığını ve neden bir Hilbert düzlemi olmadığını açıklamak;
- Dünya üzerindeki üçgenleri bilgisayarla çözmek.

## Ön koşullar

A1'den $\mathbb{R}^3$ uzayının [[inner-product|iç çarpımı]], [[cross-product|vektörel çarpımı]], [[determinant|determinant]] ve [[orthogonal-matrix|ortogonal matrisler]] gerekir. $0$'dan geçen bir düzleme göre yansıma bir [[householder-reflection|Householder yansımasıdır]]. Bölüm 1'den Playfair aksiyomu (@def:hax-playfair) ve Hilbert düzlemleri (@def:hax-hilbert-plane) gerekir.
