---
title: Yükselen su
source: content/G9-differential-topology/06-morse-theory/01-mrse-opening.md
source_hash: "318e570d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@fig:mrse-opening içindeki suyu adım adım izliyor ve ne olduğunu yazıyoruz. Bölümün geri kalanı, listenin eksiksiz olduğunu ispatlar.

## Dört an

$R > r > 0$ olsun ve simit şu yüzey olsun:
$$ \bigl( (R + r\cos u) \sin v, \ r \sin u, \ (R + r\cos u)\cos v \bigr) , \qquad u, v \in \mathbb{R}/2\pi\mathbb{Z} . $$ {#eq:mrse-torus}
Ekseni yataydır, yani halka dik durur. $h = (R + r\cos u)\cos v$ yükseklik olsun ve $T_a$, $h \leq a$ olan parça olsun. Türevler şunlardır:
$$ h_u = -r \sin u \cos v , \qquad h_v = -(R + r \cos u) \sin v . $$
Her ikisi ancak ve ancak $\sin v = 0$ ve $\sin u = 0$ ise sıfır olur. Bu bize en alçak noktayı, deliğin en alçak noktasını, deliğin en yüksek noktasını ve en yüksek noktayı verir; yükseklikleri sırasıyla $-R-r$, $-R+r$, $R-r$ ve $R+r$'dir.

| Düzey $a$ | $T_a$ | $\chi(T_a)$ | Ne eklendi |
| --- | --- | --- | --- |
| $a < -R-r$ | boş | $0$ | hiçbir şey |
| $-R-r < a < -R+r$ | bir disk | $1$ | bir nokta |
| $-R+r < a < R-r$ | bir dairesel halka | $0$ | bir doğru parçası |
| $R-r < a < R+r$ | delikli bir simit | $-1$ | bir doğru parçası |
| $a \geq R+r$ | simit | $0$ | bir disk |

Son sütun, değişimi homotopi farkıyla betimler. $-R+r$ yüksekliğinde diskin kenarının iki parçası buluşur. Bu andan sonra su altındaki parça, kenarının iki yerini birleştiren bir şeridi olan bir disktir. Şeridi orta çizgisine, yani diske iki ucundan yapıştırılmış bir doğru parçasına büzebiliriz. $R-r$ yüksekliğinde aynı şey yeniden olur. En tepede bir disk deliği kapatır.

## Neyi ispatlayacağız

Dört noktanın her birinin yakınında yükseklik bir kuadratik forma benzer. En altta $s^2 + t^2$ artı bir sabittir, deliğin iki noktasında $-s^2 + t^2$, en tepede ise $-s^2 - t^2$'dir. Eksi işaretlerinin sayısı $0$, $1$, $1$, $2$'dir. Bu, eklenen şeyin boyutudur: bir nokta, bir doğru parçası, bir doğru parçası ve bir disk. Bu sayı kritik noktanın indeksidir.

Bölüm, bir $M$ manifoldu üzerinde bütün kritik noktaları bu türden olan bir $f$ fonksiyonu hakkında üç şey ispatlar.

1. $f^{-1}([a, b])$ kompaktsa ve $[a, b]$ içinde hiçbir kritik değer yoksa $f \leq a$ ve $f \leq b$ difeomorftur (@sec:mrse-regular).
2. $f^{-1}([a, b])$ kompaktsa, $\lambda$ indeksli tek bir kritik nokta içeriyorsa ve orada $a < f < b$ ise $f \leq b$, homotopi farkıyla, $f \leq a$ ile $\lambda$ boyutlu bir hücreden oluşur (@sec:mrse-cells).
3. Her manifoldun böyle fonksiyonları vardır ve olağan durum bunlardır (@sec:mrse-existence).

Demek ki yukarıdaki tablo, her manifoldda ve her boyutta olabilecek her şeyi gösterir. Üçüncü sütun bunun bir kullanımını şimdiden gösteriyor: $\chi$ bir noktada ve bir diskte $1$ artar, bir doğru parçasında $1$ azalır. Simit için toplam $1 - 1 - 1 + 1 = 0$'dır, oysa onun birçok yükseklik fonksiyonundan yalnızca birini seçtik.

::: check chk:mrse-opening
1. Bir küre bir masanın üzerinde duruyor ve tepesine, küçük bir göl tutacak şekilde bir çukur bastırılıyor. Yüksekliğin hangi kritik noktaları vardır ve bunların her birinde ne eklenir?
2. @eq:mrse-torus ile verilen halkayı baş aşağı çevirirsek dört kritik noktada ne eklenir?
3. Kapalı bir yüzey üzerindeki bir yükseklik fonksiyonunun bir en alçak noktası, bir en yüksek noktası ve bir doğru parçasının eklendiği $k$ noktası olduğunu varsayalım. $\chi$ kaçtır?
:::
