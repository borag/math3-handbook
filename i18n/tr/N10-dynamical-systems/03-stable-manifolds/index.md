---
title: Kararlı ve kararsız manifoldlar
source: content/N10-dynamical-systems/03-stable-manifolds/index.md
source_hash: "0f6973d5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$H(x, y) = (1 - 1.4 x^2 + y, \, 0.3 x)$ ile verilen Hénon dönüşümünün $p_+ = (0.6314, 0.1894)$ noktasında bir eyeri vardır. Bölüm 2, $p_+$ yakınında dönüşümün türeviyle eşlenik olduğunu gösterdi; bu yüzden $p_+$'ya yakınsayan noktalar $p_+$'dan geçen bir eğri oluşturur. @fig:stm-opening içindeki gibi, bu eğriyi ve geriye doğru $p_+$'ya yakınsayan noktaların eğrisini $p_+$'dan uzaklara kadar izleyin. İki eğri pürüzsüzdür, kıvrılırlar ve birbirini keserler. Her kesişim, yörüngesi hem ileriye hem geriye doğru $p_+$'ya yakınsayan bir noktadır ve böyle bir noktanın yakınında dinamik, yazı tura atmanın dinamiği kadar karmaşıktır.

::: figure fig:stm-opening {fig=n10-stm-opening panels=2 width=1.0}
$a = 1.4$, $b = 0.3$ ile Hénon dönüşümü ve eyeri $p_+$. (a) $p_+$'nın kararsız manifoldu (vurgulu), @alg:stm-unstable algoritmasıyla hesaplanmıştır, çekicin $400$ noktasıyla (gri) birlikte; manifold çekici boyunca uzanır. (b) $p_+$ yakınında, $p_+$'nın kararlı manifoldundan bir parça (kesikli çizgi) ve kararsız manifold. Bunlar homoklinik noktalarda transversal olarak kesişir.
:::

Bu bölüm, iki eğrinin her boyutta, hem dönüşümler hem akışlar için manifold olduğunu ispatlar. N4, bir akışın düzlemsel eyeri için kararlı manifold teoremini sınırlı çözümler üzerindeki bir büzülmeyle ispatladı ve genel durumu ifade etti. Burada teoremi iki kez ispatlıyoruz. Hadamard'ın grafik dönüşümü bir grafiği ileri iter ve görüntülerin yakınsadığını gösterir. Bu yöntem, kararsız manifoldu ve onu çizen bir algoritmayı verir. Perron'un yöntemi, sabit nokta yakınında kalan yörüngeler için bir integral denklemi çözer. Bu yöntem, bir akışın kararlı manifoldunu doğrudan verir. Sonra manifoldların dönüşüm kadar pürüzsüz olduğunu gösteririz, teoremi periyodik yörüngelere genişletiriz ve bir kararlı ile bir kararsız manifold karşılaştığında ne olduğunu inceleriz. Melnikov fonksiyonu bu tür karşılaşmaları pertürbe edilmiş bir sistemde yakalar. Son kısım, ne genişletilen ne de büzülen yönlerdeki dinamiği taşıyan merkez manifoldunu ele alır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- basit bir dönüşümün bir sabit noktasının kararlı ve kararsız kümelerini bulmak ve bunların değişmez olduğunu doğrulamak;
- dönüşümler için kararsız manifold teoremini değişmez koniler ve grafik dönüşümüyle, akışlar için kararlı manifold teoremini ise Perron yöntemiyle ispatlamak;
- yerel manifoldların $C^1$ olduğunu ve özuzaylara teğet olduğunu ispatlamak;
- düzlemin bir dönüşümünün kararsız manifoldunu, @alg:stm-unstable içindeki gibi bir temel doğru parçasıyla hesaplamak;
- hiperbolik bir periyodik yörüngenin kararlı ve kararsız manifoldlarını betimlemek ve bunların dairesel halka mı yoksa Möbius şeridi mi olduğuna karar vermek;
- homoklinik ve heteroklinik noktaları tanımlamak ve tek bir transversal homoklinik noktanın neden sonsuz sayıda homoklinik noktayı zorunlu kıldığını açıklamak;
- düzlemsel bir Hamilton sisteminin periyodik bir pertürbasyonunun Melnikov fonksiyonunu hesaplamak ve sıfırlarını kullanarak transversal homoklinik noktaları öngörmek;
- bir merkez manifoldunu kuvvet serisiyle hesaplamak ve hiperbolik olmayan bir denge noktasının kararlılığına karar vermek için kullanmak.

## Ön koşullar

Bölüm 2'den hiperbolik sabit noktalara (@def:hgr-hyperbolic-fixed-point), uyarlanmış norma (@thm:hgr-adapted-norm), kesmeye (@prop:hgr-cutoff), birim zaman dönüşümüne (@prop:hgr-time-one) ve bir periyodik yörüngenin Floquet çarpanlarına (@prop:hgr-cycle-multipliers) ihtiyacınız vardır. N4'ten kararlı kümeye ve düzlemsel kararlı manifold teoremine (@def:lzn-stable-set, @thm:lzn-stable-manifold, @prop:lzn-planar-saddle), Grönwall eşitsizliğine (@thm:dep-gronwall), başlangıç koşullarına türevlenebilir bağımlılığa (@thm:dep-differentiable) ve Liouville formülüne (@thm:dep-liouville) ihtiyacınız vardır. N3'ten büzülme dönüşümü teoremine (@thm:cmap-banach), sınırlı sürekli fonksiyonların Banach uzayına (@thm:nsp-ck-banach) ve ters fonksiyon teoremine (@thm:bder-inverse-function) ihtiyacınız vardır.
