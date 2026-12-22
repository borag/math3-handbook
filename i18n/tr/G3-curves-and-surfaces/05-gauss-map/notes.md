---
title: Notlar
source: content/G3-curves-and-surfaces/05-gauss-map/notes.md
source_hash: "c0690d30"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Euler, yüzeylerin eğrilik teorisini Berlin Akademisi'nin 1760 yılı bildirilerinde yer alan ve 1767'de basılan makalesiyle başlattı [@euler1767b]. Bir yüzeyi, bir noktadaki normalinden geçen düzlemlerle kesti ve kesitlerin eğriliklerinin $L + M\cos 2\phi + N\sin 2\phi$ biçiminde olduğunu buldu. Böylece üç kesit bütün öbürlerini belirler ve eğriliği en büyük ve en küçük olan kesitler birbirine diktir. Bir kesitin yarıçapını en büyük ve en küçük yarıçap cinsinden yazdı. Bu, @eq:gmap-euler ile verilen formüldür (@exr:gmap-euler1767).

Meusnier, yüzeylerin eğriliği üzerine yazdığı makaleyi Şubat 1776'da Paris Akademisi'nde okudu ve makale 1785'te basıldı [@meusnier1785]. Normal kesitler için Euler'e atıf yapar ve eğik kesitleri ekler. Teğet düzlemle $\omega$ açısı yapan bir düzlemin kesitinin yarıçapı $R'\sin\omega$ olur. Burada $R'$, teğeti aynı olan normal kesitin yarıçapıdır. Bütün bu çemberler tek bir küre üzerindedir. Bu, @thm:gmap-meusnier ile verilen teoremdir (@exr:gmap-meusnier1785). Ayrıca, her noktada iki asli yarıçapı eşit olan tek yüzeyin küre olduğunu gösterdi. Katenoidi ve helikoidi, asli yarıçapları eşit ve ters işaretli olan yüzeyler olarak buldu. Bunları Bölüm 11 ele alır.

Charles Dupin, École polytechnique'te Monge'un öğrencisiydi. 1813 tarihli Développements de géométrie adlı kitabında göstergeyi tanıttı: bu, teğet düzlemdeki bir koniktir ve yarıçaplarının kareleri normal kesitlerin eğrilik yarıçaplarıdır [@dupin1813]. Eşlenik teğetleri inceledi ve eğrilik yarıçaplarının toplamının bütün çiftler için aynı olduğunu buldu (@exr:gmap-dupin1813). Kitap, Institut'nun bu konudaki raporunu da basar. Rapor, hiperboloidin ve hiperbolik paraboloidin ana doğrularının göstergenin asimptotları olduğunu belirtir. Monge'un yarıçapları eşit olan noktalara göbek noktası dediğini söyler. Olinde Rodrigues, @thm:gmap-rodrigues ile verilen teoremi 1815'te yayımladı.

Gauss, küreye giden dönüşümü tanımladı ve ikinci formu $D$, $D'$, $D''$ harfleriyle yazdı. Eğrilik ölçüsünü, küre üzerindeki alanların yüzey üzerindeki alanlara oranı olarak buldu [@gauss1827]. Bölüm 6 bu orandan başlar.

## Buradan nereye

Bölüm 6, şekil operatörünün determinantını ve izinin yarısını alır: Gauss eğriliği $K = k_1k_2$ ve ortalama eğrilik $H = (k_1 + k_2)/2$. Bunları birçok yüzey için hesaplar. Bölüm 7, birinci ve ikinci temel formun Gauss ve Codazzi-Mainardi denklemlerini sağladığını ve yüzeyi bir rijit hareket farkıyla belirlediğini gösterir. Oradaki Gauss teoremi, asli eğrilikler bağlı olmasa da $K$'nin yalnızca birinci forma bağlı olduğunu söyler. Bölüm 8, normal eğriliği jeodezikleri, yani ivmesi yüzeye normal olan eğrileri tanımlamak için kullanır. Her noktada $k_1 + k_2 = 0$ olan minimal yüzeyler Bölüm 11'in konusudur. Daha yüksek boyutlarda bir hiperyüzeyin şekil operatörü, her teğet uzayın öz-eşlenik bir dönüşümüdür ve spektral teorem asli eğrilikleri aynı biçimde verir.

## Başka kitaplar

[@docarmo2016, Kısım 3-2 ve 3-3], Gauss dönüşümünü, ikinci temel formu, normal eğriliği ve asli eğrilikleri tanımlar ve bunları yerel koordinatlarda hesaplar. Eğrilik çizgilerini, asimptotik doğrultuları, Dupin göstergesini ve göbek noktaları teoremini içerir. [@pressley2010, Bölüm 7 ve 8], ikinci temel formu burada kullandığımız işaretle tanımlar ve normal eğriliği, Euler teoremini, Rodrigues teoremini ve göbek noktalarını ele alır. Mathlib, öz-eşlenik doğrusal dönüşümleri `LinearMap.IsSymmetric` olarak, gerçek özdeğerleri ve özvektörlerden oluşan ortonormal tabanı ile birlikte içerir. Hermitsel matrislerin özdeğerlerini de `Matrix.IsHermitian.eigenvalues` olarak içerir [@mathlib2026]. $\mathbb{R}^3$ içindeki bir yüzeyin Gauss dönüşümünü ya da ikinci temel formunu içermez.
