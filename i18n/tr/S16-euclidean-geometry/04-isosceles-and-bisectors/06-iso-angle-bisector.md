---
title: Açıortay bir geometrik yer olarak
source: content/S16-euclidean-geometry/04-isosceles-and-bisectors/06-iso-angle-bisector.md
source_hash: "931a1c86"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Orta dikme, iki noktaya eşit uzaklıktaki noktaların geometrik yeridir. Şimdi iki noktanın yerine iki doğru koyuyoruz. Bir açının iki kolundan eşit uzaklıktaki noktalar hangileridir? Cevap *açıortay*dır (S12 ve @exr:prf-bisector-unique): $\angle AOB$ açısının iç bölgesinde, $\angle AOD = \angle DOB$ olan $OD$ ışınıdır. Doğrulara uzaklık, @def:iso-distance-to-line içindeki gibi dikmeler boyunca ölçülür, bu yüzden ispat @fig:iso-angle-bisector içindeki gibi dik üçgenler kullanır.

::: figure fig:iso-angle-bisector {fig=s16-iso-angle-bisector width=0.6}
$OD$ ışını $\angle AOB$ açısını iki eş açıya ayırır. Üzerindeki $P$ noktasının $OA$ üzerindeki dikme ayağı $F$, $OB$ üzerindeki dikme ayağı $G$'dir. $OFP$ ve $OGP$ dik üçgenlerinin hipotenüsü ortaktır ($OP$), bu yüzden eştirler ve $PF = PG$ olur.
:::

::: theorem thm:iso-angle-bisector (Açıortay teoremi)
$\angle AOB$ bir açı ve $P \ne O$ bir nokta olsun. $OA$ ve $OB$ doğruları için $F$ ve $G$, $P$ noktasından bu doğrulara indirilen dikmelerin ayakları olsun.

(a) $P$ noktası $\angle AOB$ açısının açıortayı üzerindeyse, $F$ noktası $OA$ ışını üzerindedir, $G$ noktası $OB$ ışını üzerindedir ve $PF = PG$ olur.

(b) $P$ noktası $\angle AOB$ açısının iç bölgesindeyse, $F$ ve $G$ ayakları $OA$ ve $OB$ ışınları üzerindeyse ve $O$'dan farklıysa, ayrıca $PF = PG$ ise, $P$ noktası $\angle AOB$ açısının açıortayı üzerindedir.
:::

::: proof
(a) @fig:iso-angle-bisector içindeki gibi $P$ açıortay üzerinde olsun. O zaman $\angle AOP = \frac{1}{2}\angle AOB < 90^\circ$ olur. Önce $F$ noktasının $OA$ ışını üzerinde olduğunu ve $F \ne O$ olduğunu gösterelim. $F = O$ olsaydı $\angle AOP = 90^\circ$ olurdu, bu yanlıştır. $F$ noktası $OA$ ışınının zıt ışını üzerinde olsaydı, $\angle POF = 180^\circ - \angle AOP > 90^\circ$ olurdu (komşu bütünler açılar). O zaman $\triangle POF$ üçgeninde $F$'de bir dik açı, $O$'da bir geniş açı bulunurdu. Bu, iç açılar toplamına aykırıdır (@thm:pll-angle-sum). Demek ki $F$ noktası $OA$ ışını üzerindedir ve $\angle POF = \angle AOP$ olur. Aynı biçimde $G$ noktası $OB$ ışını üzerindedir ve $\angle POG = \angle BOP$ olur.

| İfade | Gerekçe |
| --- | --- |
| 1. $\angle POF = \angle POG$ | ikisi de $\frac{1}{2}\angle AOB$ değerine eşit |
| 2. $\angle PFO = \angle PGO = 90^\circ$ | $F$ ve $G$ dikme ayaklarıdır |
| 3. $OP = OP$ | dik açıların karşısındaki aynı doğru parçası |
| 4. $\triangle POF \cong \triangle POG$ | 1, 2, 3 ve AAK (@thm:pll-aas) |
| 5. $PF = PG$ | 4 |

(b) Şimdi $P$ iç bölgede olsun, $PF = PG$ olsun ve ayaklar kolların üzerinde olsun.

| İfade | Gerekçe |
| --- | --- |
| 1. $\angle PFO = \angle PGO = 90^\circ$ | $F$ ve $G$ dikme ayaklarıdır |
| 2. $OP = OP$, $PF = PG$ | ortak hipotenüs ve verilen |
| 3. $\triangle OFP \cong \triangle OGP$ | 1, 2 ve DHK (@thm:iso-rhs) |
| 4. $\angle FOP = \angle GOP$ | 3 |
| 5. $\angle AOP = \angle POB$ | 4, çünkü $F$ noktası $OA$ ışını üzerinde, $G$ noktası $OB$ ışını üzerindedir |
| 6. $OP$ ışını açıortaydır | 5, $P$ iç bölgededir ve @exr:prf-bisector-unique |
:::

Demek ki bir açının içinde, ayaklar kolların üzerine düştüğü sürece, açıortay iki koldan eşit uzaklıktaki noktaların geometrik yeridir.

::: remark rem:iso-feet (Ayaklar ne zaman kolların üzerine düşer)
\(b) içindeki ayaklarla ilgili koşulu yalnızca geniş açılarda ayrıca denetlemek gerekir. $\angle AOB \le 90^\circ$ ise ve $P$ onun iç bölgesindeyse, iki ayak da kolların üzerine düşer. İspatını @exr:iso-feet-on-arms ister. Geniş bir açı için, iç bölgede $OA$ koluna yakın ve uzakta bir $P$ noktası alın. Bu noktanın $OB$ doğrusu üzerindeki ayağı, $OB$ ışınının zıt ışını üzerine düşebilir. Ama böyle bir $P$ noktası iki doğrudan eşit uzaklıkta olamaz (Alıştırma 4.18). Koşul yalnızca buradaki ispatı kısaltır.
:::

Uzaklıkları ışınlara değil de $OA$ ve $OB$ doğrularının tamamına ölçersek, geometrik yer daha büyük olur. $O$'da kesişen iki doğru dört açı oluşturur ve iki doğrudan eşit uzaklıktaki noktalar, bu dört açının açıortaylarını oluşturan iki doğrunun noktalarıdır. Bu iki açıortay doğrusu birbirine diktir, çünkü bir açının yarısı ile bütünlerinin yarısının toplamı $90^\circ$'dir.

::: example ex:iso-bisector-distance (60 derecelik bir açının açıortayı üzerindeki nokta)
$\angle AOB = 60^\circ$ olsun ve $P$ noktası onun açıortayı üzerinde olsun, $OP = 10$ cm. (a) gereği $F$ ve $G$ ayakları kolların üzerindedir ve $PF = PG$ olur. $OFP$ üçgeninin açıları $O$'da $30^\circ$, $F$'de $90^\circ$ ve dolayısıyla $P$'de $60^\circ$'dir. Bu üçgen, @pit:iso-proportional içindeki gibi, kenarı $OP$ olan bir eşkenar üçgenin yarısıdır, bu yüzden $PF = \frac{1}{2} OP = 5$ cm olur. Demek ki $P$ noktası her koldan 5 cm uzaktadır.
:::

::: example ex:iso-bisector-two-column (Açıortay teoremiyle bir ispat)
$\triangle ABC$ üçgeninde $\angle A$ açısının açıortayı $BC$ kenarını $D$ noktasında keser ve $AB = AC$ olsun. $F$ ve $G$, $D$ noktasından $AB$ ve $AC$ doğrularına indirilen dikmelerin ayakları olsun. $BF = CG$ olduğunu ispatlayalım.

| İfade | Gerekçe |
| --- | --- |
| 1. $DF = DG$ | $D$ noktası $\angle A$ açısının açıortayı üzerindedir: @thm:iso-angle-bisector (a) |
| 2. $BD = CD$ | tepe noktasından inen açıortay orta noktaya gider: @prop:iso-apex-line |
| 3. $\angle DFB = \angle DGC = 90^\circ$ | $F$ ve $G$ dikme ayaklarıdır |
| 4. $\triangle DFB \cong \triangle DGC$ | 1, 2, 3 ve DHK (@thm:iso-rhs) |
| 5. $BF = CG$ | 4 |
:::

::: example ex:iso-incentre-preview (Bir üçgenin üç açıortayı)
$\triangle ABC$ üçgeninde $\angle B$ ve $\angle C$ açılarının açıortayları $I$ noktasında kesişsin. (a) gereği $I$ noktası $BA$ ve $BC$ doğrularından eşit uzaklıktadır ve $CB$ ile $CA$ doğrularından da eşit uzaklıktadır. Demek ki $I$ noktası $AB$ ve $AC$ doğrularından eşit uzaklıktadır. Bölüm 9 ayaklarla ilgili koşulu kontrol eder ve (b) ile $I$ noktasının $\angle A$ açısının açıortayı üzerinde de olduğu sonucuna varır. $I$ noktası, üç kenara teğet olan çemberin merkezidir.
:::

::: check chk:iso-angle-bisector
1. $P$ noktası $\angle AOB$ açısının açıortayı üzerindedir ve $OA$ doğrusuna 4 cm uzaktadır. $OB$ doğrusuna uzaklığı kaçtır?
2. $\angle AOB = 70^\circ$ açısının içindeki bir $P$ noktası her koldan 3 cm uzaktadır. $\angle AOP$ kaçtır?
3. \(a) maddesinin ispatı neden Bölüm 3'teki iç açılar toplamına ihtiyaç duyar?
:::
