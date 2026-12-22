---
title: Notlar
source: content/N5-complex-analysis/11-entire/notes.md
source_hash: "7f5964ca"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Euler, 1748 tarihli Introductio adlı eserinde $\sin \pi z = \pi z \prod (1 - z^2/n^2)$ çarpımını yazdı [@euler1748]. Bu sıfırlara sahip bir fonksiyonun sonsuz dereceli bir polinom olduğunu savundu. Çarpımdan $\sum 1/n^2 = \pi^2/6$ eşitliğini ve çift kuvvetlerin öbür toplamlarını okudu. Bu akıl yürütme, $e^{z}$ gibi sıfırı olmayan bir çarpanın bulunmasını dışlamıyordu. Çarpanın $1$ olduğunun ispatı daha sonra geldi.

Weierstrass bu ispatı 1876 tarihli incelemesinde genel bir biçimde verdi [@weierstrass1876]. İstenen sıfırlara sahip bir tam fonksiyonu $E_p$ çarpanlarından kurdu ve her tam fonksiyonun böyle bir çarpımın $e^{g}$ ile çarpımı olduğunu gösterdi. 1884'te Weierstrass'ın öğrencisi Gösta Mittag-Leffler, bir meromorf fonksiyonun kutupları ve esas kısımları için aynısını yaptı [@mittagleffler1884].

Jacques Hadamard, 1893'te bir tam fonksiyonun büyümesi ile sıfırları arasındaki bağı inceledi [@hadamard1893]. Amacı Riemann zeta fonksiyonuydu ve $e^{g}$ çarpanı üzerine teoremi, 1896 tarihli asal sayı teoremine giden bir adımdı. Johan Jensen formülünü 1899'da yayımladı [@jensen1899]. Wilhelm Blaschke, $\sum (1 - |a_n|) < \infty$ koşulunu 1915'te, sınırlı holomorf fonksiyon dizileri üzerine bir makalede buldu [@blaschke1915].

## Buradan nereye

Bölüm 12, $1/\Gamma$ fonksiyonunu cinsi $1$ olan bir Weierstrass çarpımı olarak yazar. Bu çarpım, $\gamma$ Euler sabiti olmak üzere, $e^{\gamma z}$ ile @exr:ent-gamma-preview içindeki $G$ fonksiyonunun çarpımıdır. Bu, sinüs çarpımından yansıma formülünü verir. N1, Bölüm 12'de Wallis çarpımı Stirling formülüne götürdü ve @sec:ent-sine kısmında bu çarpımın ikinci bir ispatı veriliyor. D2'de Jacobi üçlü çarpımı bir teta serisini sonsuz çarpım olarak yazar ve sade bir dille söylersek, aynı türden bir çarpımla bölüntüleri sayar. Blaschke çarpımları, N7'deki Hardy uzayları teorisinin başlangıcıdır. Orada diskteki her sınırlı holomorf fonksiyon, bir Blaschke çarpımı ile sıfırı olmayan bir fonksiyonun çarpımıdır. T3'te zeta fonksiyonu asallar üzerinden bir çarpımdır ve Hadamard teoremi $\zeta$ fonksiyonunu sıfırları üzerinden bir çarpım olarak yazar. Bölüm 13, Weierstrass $\wp$ fonksiyonunu kurmak için @exr:ent-mittag-leffler-proof içindeki seriyi kullanır.

## Başka kitaplar

[@ahlfors1979, Bölüm 5], sonsuz çarpımları, Weierstrass ve Mittag-Leffler teoremlerini, Jensen formülünü ve Hadamard teoremini burada izlenen sırayla ele alır. [@steinshakarchi2003, Bölüm 5] önce Jensen formülünü ispatlar ve onu Hadamard teoremini ispatlamak için kullanır. [@titchmarsh1939, Bölüm 8], Borel ile Carathéodory'nin lemmasıyla birlikte tam fonksiyonların mertebesini kapsamlı biçimde anlatır.
