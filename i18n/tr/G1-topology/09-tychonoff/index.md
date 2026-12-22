---
title: Tychonoff teoremi
source: content/G1-topology/09-tychonoff/index.md
source_hash: "86edd39a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 5, iki kompakt uzayın çarpımının kompakt olduğunu, dolayısıyla sonlu sayıda kompakt uzayın çarpımının da kompakt olduğunu ispatladı. Bu bölüm aynı sonucu, indis kümesi ne olursa olsun, kompakt uzayların her ailesi için ispatlıyor. O zaman birim aralığın kopyalarının çarpımı olan $[0, 1]^J$ de kompakttır; burada $J$ kümesinin her elemanı için bir kopya vardır. @fig:tych-opening içindeki resim bu küpün bir temel açık kümesini gösteriyor. Bu küme sonlu sayıda koordinatı kısıtlar ve diğerlerinin hepsini serbest bırakır.

::: figure fig:tych-opening {fig=g1-tych-opening width=0.9}
$[0, 1]^J$ küpünün bir temel açık kümesi; her koordinat düşey bir aralık olarak çizilmiştir. Küme $j_1$, $j_2$ ve $j_3$ koordinatlarını renkli aralıklarla kısıtlar, diğer bütün koordinatları serbest bırakır. Küpün bir noktası $J$ üzerinde bir fonksiyondur ve her aralıkta tek bir değerden geçen bir yol olarak çizilir; düz yol kümenin içindedir, kesikli yol değildir.
:::

İspat, Bölüm 8'in araçlarıyla kısadır. Çarpım üzerindeki bir ultrafiltre her çarpana bir ultrafiltre gönderir, bunların her biri yakınsar ve limitler, ilk ultrafiltrenin yakınsadığı bir noktayı oluşturur. Seçim aksiyomu iki yerde devreye girer ve Kelley hiçbir ispatın ondan kaçınamayacağını gösterdi: Tychonoff teoremi seçim aksiyomunu gerektirir. Son kısımlar teoremi kullanır. $\{ 0, 1 \}^J$ Cantor küplerinin kompakt olduğunu ve her sonlu parçasının bir $k$-boyaması olan bir çizgenin kendisinin de bir $k$-boyaması olduğunu ispatlarlar. Sonra tam regüler bir uzayın en büyük kompaktlaştırmasını kurarlar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- Tychonoff teoremini ifade etmek ve onun tüp lemmasıyla ve kutu topolojisiyle neden ispatlanamadığını söylemek;
- teoremi ultrafiltrelerle ispatlamak ve seçim aksiyomunun nerede devreye girdiğini söylemek;
- Alexander alt taban lemmasını ispatlamak ve onunla ikinci bir ispat vermek;
- Tychonoff teoreminin seçim aksiyomunu gerektirdiğini söyleyen Kelley teoremini ispatlamak;
- çarpımların kompaktlığını kullanarak de Bruijn ve Erdős teoremini ve mantığın kompaktlık teoremini ispatlamak;
- tam regüler bir uzayın ve $\mathbb{N}$'nin Stone-Čech kompaktlaştırmasını kurmak.

## Ön koşullar

F3'ten seçim aksiyomunu, Zorn lemmasını ve ultrafiltre lemmasını bilmeniz gerekir (@def:cho-choice-function, @thm:cho-zorn, @thm:club-ultrafilter-exists). N3'ten Cantor kümesini ve Hilbert küpünü bilmeniz gerekir (@def:cpt-cantor-set, @prop:cpt-cantor-digits, @def:cpt-hilbert-cube). Bölüm 3 ve 5'ten çarpım topolojisini, tüp lemmasını ve kapalı kümelerle kompaktlığı bilmeniz gerekir (@def:spq-product, @def:spq-box, @thm:tcpt-tube, @thm:tcpt-finite-product, @thm:tcpt-fip, @thm:tcpt-homeomorphism). Bölüm 7 ve 8'den bir küpe gömmeyi ve ultrafiltrelerle kompaktlığı bilmeniz gerekir (@thm:ury-cube-embedding, @prop:fil-image-ultrafilter, @thm:fil-compact-ultrafilters).
