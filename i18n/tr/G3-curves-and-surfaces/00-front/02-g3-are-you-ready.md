---
title: Hazır mısınız?
source: content/G3-curves-and-surfaces/00-front/02-g3-are-you-ready.md
source_hash: "f08b96ff"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu test, bu kitabın N2 Çok Değişkenli Analiz, A1 Doğrusal Cebir ve A2 İleri Doğrusal Cebir kitaplarından kullandığı becerileri kontrol eder. 15 sorudan oluşur. Soruları kalemle çözün, bilgisayar kullanmayın. Çoğu kişi için yaklaşık 60 dakika gerekir. Cevaplar kitabın sonunda, @sec:g3-answers kısmındadır ve her cevap, beceriyi öğreten N2, A1 ya da A2 kısmının adını verir.

12 ya da daha fazla doğru cevabınız varsa Bölüm 1 ile başlayın. Bir soruyu kaçırırsanız, cevabında adı geçen kısmı, bu kitabın o beceriye ihtiyaç duyan bölümüne gelmeden önce okuyun. 1'den 3'e kadar olan sorular Bölüm 1, 2 ve 8 için gereklidir. 4'ten 6'ya kadar olan sorular Bölüm 3'ten itibaren gereklidir. 7 ve 8 numaralı sorular Bölüm 4, 6 ve 10 için, 9 ve 10 numaralı sorular Bölüm 2, 9 ve 10 için gereklidir. 11'den 15'e kadar olan sorular Bölüm 1, 5 ve 6 için gereklidir.

## Eğriler

1. $0 \le t \le 1$ için $\boldsymbol{\gamma}(t) = (e^t \cos t, e^t \sin t, e^t)$ eğrisinin yay uzunluğunu bulun.
2. $\boldsymbol{\gamma}(t) = (\cos t, \sin t, t)$ helisinin eğriliğini ve burulmasını bulun. Önce onu yay uzunluğuyla yeniden parametrize edin.
3. $\kappa > 0$ olan birim hızlı bir eğri için Frenet denklemlerini yazın. Bunları kullanarak $\mathbf{B}'$ vektörünün $\mathbf{N}$ vektörüne paralel olduğunu gösterin.

## Türevler ve seviye kümeleri

4. $h(x, y) = x^2 - y^2$ fonksiyonunun grafiğinin $(1, 1, 0)$ noktasındaki teğet düzlemini bulun.
5. $f(x, y, z) = x^2 + y^2 - z^2 - 1$ için 0'ın bir regüler değer olduğunu gösterin. $f = 0$ seviye kümesinin $(1, 0, 0)$ noktasındaki teğet uzayını bulun.
6. $f(x, y) = x^2 + 3xy + y^2$ fonksiyonunun kritik noktasını bulun ve bunun yerel minimum mu, yerel maksimum mu, yoksa eyer noktası mı olduğuna karar verin.

## Yüzeyler ve integraller

7. $\mathbf{x}(u, v) = (u, v, uv)$ olsun. $\mathbf{x}_u \times \mathbf{x}_v$ vektörünü ve $\mathbf{x}(1, 2)$ noktasındaki birim normali hesaplayın.
8. $\mathbf{x}(\varphi, \theta) = (\sin\varphi \cos\theta, \sin\varphi \sin\theta, \cos\varphi)$ parametrizasyonunu kullanarak birim kürenin $z \ge 1/2$ olan kısmının alanını bulun.
9. Bir eğrisel integral kullanarak $x = a\cos t$, $y = b\sin t$, $0 \le t \le 2\pi$ elipsinin içinde kalan alanı bulun.
10. $0 \le t \le 2\pi$ için $\boldsymbol{\gamma}(t) = (\cos 2t, \sin 2t)$ eğrisinin orijin etrafındaki dolanım sayısını bir integral olarak bulun.

## Doğrusal cebir

11. $\mathbf{u} = (1, 2, 0)$ ve $\mathbf{v} = (0, 1, 3)$ için $\lVert \mathbf{u} \times \mathbf{v} \rVert^2 = \lVert \mathbf{u} \rVert^2 \lVert \mathbf{v} \rVert^2 - (\mathbf{u} \cdot \mathbf{v})^2$ eşitliğini iki tarafı da hesaplayarak ispatlayın. Sol taraf neyi ölçer?
12. $Q$, $z$ ekseni etrafında $\theta$ açısıyla dönmenin matrisi olsun. $Q$'yu yazın ve $Q^{\mathsf{T}} Q = I$ ile $\det Q = 1$ olduğunu kontrol edin. Determinantı $-1$ olan $3 \times 3$ boyutunda bir ortogonal matris verin.
13. $\begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$ matrisinin özdeğerlerini ve özvektörlerden oluşan bir ortonormal tabanı bulun.
14. $T$, gerçek bir iç çarpım uzayında öz-eşlenik bir operatör olsun ve $\lambda \ne \mu$ için $T\mathbf{v} = \lambda\mathbf{v}$ ile $T\mathbf{w} = \mu\mathbf{w}$ olsun. $\langle \mathbf{v}, \mathbf{w} \rangle = 0$ olduğunu ispatlayın.
15. $q(x, y) = x^2 + 4xy + y^2$ kuadratik formunun imzasını bulun. Bu form pozitif tanımlı mıdır?
