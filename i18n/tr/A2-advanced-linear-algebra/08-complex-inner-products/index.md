---
title: Karmaşık iç çarpım uzayları
source: content/A2-advanced-linear-algebra/08-complex-inner-products/index.md
source_hash: "399a5d14"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir ses kartı bir sinyali bir sayı listesi olarak kaydeder, örneğin sekiz örnek değer $x_0, \dots, x_7$. Sinyaldeki frekansları bulmak için $x$ vektörünü @fig:cip-opening ile gösterilen saf dalgaların tabanında yazın. Bu vektörlerin elemanları bir çember üzerindeki karmaşık sayılardır. Sekiz vektör ortonormaldir, bu yüzden her katsayı, A1'deki gibi, bir iç çarpımdır. Ama bu iç çarpım yeni bir iç çarpım olmalıdır. A1'deki $\sum_j z_jw_j$ standart iç çarpımı $(1, i) \cdot (1, i) = 1 + i^2 = 0$ verir ve uzunluğu 0 olan sıfırdan farklı bir vektör, uzunluklar hakkındaki her teoremi bozar.

::: figure fig:cip-opening {fig=a2-cip-opening width=0.95}
$\mathbb{C}^8$ uzayının Fourier tabanı. $k$. satır $f_k$ vektörünü gösterir: $j$. eleman $e^{2\pi i jk/8}/\sqrt8$ karmaşık sayısıdır ve kendi küçük karmaşık düzleminde bir ok olarak çizilmiştir. 0. satır yerinde durur, 1. satır (renkli) her adımda sekizde bir tur sola döner, 4. satır her adımda ters yöne döner ve 7. satır (renkli) sekizde bir tur sağa döner. Sekiz satır, bu bölümün iç çarpımına göre ortonormaldir.
:::

Çare, iki elemandan birinin eşleniğini almaktır: $\langle z, w \rangle = \overline{z_1}w_1 + \dots + \overline{z_n}w_n$. Böylece $z \neq 0$ için $\langle z, z \rangle = |z_1|^2 + \dots + |z_n|^2$ pozitif olur. Bu tek değişiklikle A1'in geometrisi karmaşık uzaylara taşınır. Bölüm sonra bir operatörün $T^*$ eşleniğini, uzunlukları koruyan üniter operatörleri ve gerçek özdeğerleri olan $T = T^*$ öz-eşlenik operatörlerini inceler. Kuantum mekaniği bu dilde yazılır. Son kısım sinyale döner: sinyalin Fourier tabanındaki koordinatları ayrık Fourier dönüşümüdür.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $\mathbb{C}^n$ uzayının ve karmaşık fonksiyonların iç çarpımıyla hesap yapmak;
- Cauchy-Schwarz eşitsizliğini ispatlamak ve Gram-Schmidt yöntemini $\mathbb{C}$ üzerinde uygulamak;
- bir doğrusal fonksiyoneli sabit bir vektörle iç çarpım olarak yazmak;
- bir dönüşümün eşleniğini, matrisinin eşlenik devriği olarak bulmak;
- bir operatörün üniter olup olmadığını test etmek;
- öz-eşlenik bir operatörün özdeğerlerinin gerçek olduğunu ispatlamak ve her operatörü $A + iB$ biçiminde ayrıştırmak;
- Fourier katsayılarını ve ayrık Fourier dönüşümünü hesaplamak.

## Ön koşullar

A1'den [[inner-product|iç çarpımlar]], [[orthonormal-basis|ortonormal tabanlar]], [[gram-schmidt|Gram-Schmidt yöntemi]], [[orthogonal-projection|ortogonal izdüşümler]], [[orthogonal-matrix|ortogonal matrisler]] ve [[symmetric-matrix|simetrik matrisler]] gerekir. Okul cebirinden karmaşık sayılar, $\bar z$ eşleniği, $|z|$ modülü ve $e^{i\theta}$ biçimi gerekir. Bu kitaptan Bölüm 3'teki dual uzay (@def:dual-space) ve $T'$ dual dönüşümü (@def:dual-map) gerekir. @sec:cip-fourier, N1'deki sürekli fonksiyonların integrallerini kullanır.
