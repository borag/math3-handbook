---
title: Bu kitap nasıl kullanılır
source: content/A15-finite-group-theory/00-front/01-a15-how-to-use.md
source_hash: "618f1a4e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Yedi farklı karttan oluşan bir deste alın. Birinci karıştırma en üstteki kartı en alta götürür. İkinci karıştırmayı siz seçersiniz; $7! = 5040$ yeniden dizilişten herhangi biri olabilir. Şimdi iki karıştırmayı istediğiniz sırayla tekrar tekrar kullanın. Destenin kaç dizilişine ulaşabilirsiniz?

Ulaşılabilen dizilişler bir grup oluşturur, dolayısıyla sayıları 5040'ı böler. 5040 sayısının 60 böleni vardır ve bunların 30'u 7'nin katıdır. Kısa bir program, ikinci karıştırmanın 5040 seçeneğinin hepsinden geçer ve yalnızca yedi cevap bulur: 7, 14, 21, 42, 168, 2520 ve 5040. Seçeneklerin 4704'ü bütün dizilişlerin yarısına ya da hepsine götürür. 168 sayısı 294 seçenekten, ilk dört sayı da birlikte öbür 42 seçenekten gelir.

84, 210 ya da 840 neden yoktur? Birinci karıştırma bütün kartları tek bir devir içinde hareket ettirir ve 7 bir asaldır. Demek ki grup, kartların eşit büyüklükte daha küçük kümelere hiçbir bölünüşünü koruyamaz; yalnızca tek tek kartlara bölünüş bunun dışındadır. Bu özelliği olan bir gruba ilkel denir ve bunlardan az vardır. Bölüm 1; 7, 14, 21 ve 42 sayılarını açıklar: bunlar 7 modülünde $x \mapsto ax + b$ dönüşümlerine karşılık gelir. Bölüm 8, 168 elemanlı grubu iki farklı yolla kurar, Bölüm 10 ise aynı soruyu herhangi bir büyüklükteki bir deste için sorar. Cevap bu kitabın dönüm noktası olan O'Nan-Scott teoremidir. Teorem, her sonlu ilkel grubun beş tipten birinden olduğunu söyler. @fig:a15-chapter-graph on bir bölümü ve birbirlerine nasıl bağlı olduklarını gösterir.

::: figure fig:a15-chapter-graph {fig=a15-front-chapter-graph width=0.95}
Bu kitabın on bir bölümü, kısa başlıklarla. Aynı kesimin kutuları aynı renktedir ve kalın çerçeve, dönüm noktasının bulunduğu Bölüm 10'u işaretler. Bir bölümden başka bir bölüme giden ok, ikinci bölümün birincisini kullandığını söyler. Bir bölüm, oklardan oluşan bir yolla kendisine ulaşılan bir bölümü de kullanabilir ve böyle bir kullanım için ok çizilmemiştir. Bir bölüm sık sık önceki bir bölümün yalnızca birkaç kısmına ihtiyaç duyar ve aşağıdaki okuma yolları bunu hesaba katar.
:::

## Neden okumalı

A3 sonlu grupları basit gruplara ayırdı, A8 bir grubu karakterleriyle inceledi. Bu kitap üçüncü bir yöntem kullanır. Mertebesi bir asalın kuvveti olan alt gruplara ve bunları normalleyen alt gruplara bakar. Bu yerel alt gruplar sık sık gruptan çok daha küçüktür ve sık sık tam olarak betimlenebilir. Şaşırtıcı olan, bütün grup hakkında ne kadar çok şey söyledikleridir.

Bir örnek, Bölüm 4'teki Burnside teoremidir. Bir $P \ne 1$ Sylow alt grubunun kendi normalleyeninin merkezinde olduğunu varsayın. O zaman $G$'nin, $P$ ile yalnızca 1'de kesişen ve bölüm grubu $P$ olan bir normal alt grubu vardır; dolayısıyla $G$, mertebesi asal olmadıkça basit değildir. İspat, varsayımda hiçbir homomorfizmanın adı geçmediği hâlde, $G$'den $P$'ye bir homomorfizma yazar. Böyle teoremlerle bir sayfa aritmetik, 168'den az elemanı olan, değişmeli olmayan tek basit grubun $A_5$ olduğunu gösterir.

Sonlu basit grupların hepsi bilinmektedir. Sınıflandırılmaları yaklaşık yüz yazarın emeğini ve on binden fazla sayfayı gerektirdi. Hiçbir kitap onu tek başına ispatlayamaz ve bu kitap bunu denemez. İfadeyi açıklar, bir ilk dersin içine alabileceği parçaları ispatlar ve en büyük aileleri kurar. Bir sonuç sınıflandırmaya dayandığında bunu her seferinde söyler.

Kitabı bitirdiğinizde şunları yapabilirsiniz:

- bir permütasyon grubunun bloklarını bulmak ve grubun ilkel mi, 2 kat geçişli mi, yoksa simetrik grubun tamamı mı olduğuna karar vermek;
- bir $p$-grubunu betimlemek için komütatörleri, Frattini alt grubunu ve $\mathbb{F}_p$ üzerindeki formları kullanmak;
- bir grubu, mertebesi indeksiyle aralarında asal olan bir normal alt grup üzerinde parçalamak ve çözülebilir bir grupta Hall alt gruplarını bulmak;
- bir transfer hesaplamak ve onunla, verilen bir mertebede hiçbir basit grup olmadığını ispatlamak;
- bir Sylow alt grubunun hangi elemanlarının grupta eşlenik olduğunu birkaç alt grubun normalleyeninden okumak;
- Frobenius gruplarını betimlemek ve çekirdeklerinin nilpotent olduğunu ispatlamak;
- Fitting alt grubunu ve genelleştirilmiş Fitting alt grubunu hesaplamak ve ikincisinin kendi merkezleyenini içermesini kullanmak;
- $\mathrm{PSL}_n(q)$, $\mathrm{PSp}_{2m}(q)$ ve $\mathrm{PSU}_n(q)$ gruplarının, az sayıda istisna dışında, basit olduğunu ispatlamak ve klasik grupların mertebelerini hesaplamak;
- sonlu bir ilkel grubun tipini bulmak ve O'Nan-Scott teoreminin ispatını açıklamak;
- sınıflandırmayı kesin olarak ifade etmek, nasıl ispatlandığını söylemek ve onu dikkatle kullanmak.

## Bu kitap kimler için

Kitap, A8 Sonlu Grupların Temsilleri'ni bitirmiş, yüksek lisansın birinci yılındaki öğrenciler içindir. Kendi başına öğrenen yetişkinler de onu kullanabilir, çünkü her alıştırmanın bir çözümü ya da ipucu vardır. A24 Asimptotik Grup Teorisi ve A26 Lie Tipi Sonlu Grupların Temsilleri bu kitaptan başlar.

Önceki kitapların şu parçalarına ihtiyacınız var.

- A3'ten: Bölüm 4'teki etkiler ve yörüngeler, Bölüm 5'teki Sylow teoremleri ve Bölüm 6'daki permütasyonlar ile $A_n$'nin basitliği. Bölüm 7'deki yarı direkt çarpımlar ve çelenk çarpımlar, Bölüm 8'deki sonlu değişmeli gruplar, Bölüm 9'daki bileşim serileri ve Bölüm 10'daki çözülebilir gruplar ve nilpotent gruplar da gerekir. Bölüm 2, A3'ün Bölüm 12'sindeki, mertebesi $p^3$ olan grupları kullanır. Bölüm 2, 3 ve 4, A3'ün Bölüm 11'indeki serbest grupları ve sunumları kullanır.
- A8'den: Kısım 2.2'deki Maschke teoremi, Bölüm 3'teki karakterler ve ortogonallikleri, Kısım 4.3'teki çekirdekler, Bölüm 5'teki indüklenmiş karakterler ve permütasyon karakterleri ve Kısım 6.1'deki çift yan kümeler. Kısım 7.5'te Burnside'ın $p^a q^b$ mertebeleri üzerine teoremi, Kısım 7.6'da Frobenius teoremi vardır. Bu kitabın Bölüm 6'sı A8, Kısım 4.2 ve 4.5'teki karakter tablolarını, Bölüm 8'i ise A8, Kısım 6.6'daki çift yan kümeleri kullanır. Bölüm 11, A8, Kısım 10.4'teki kareköklerin sayımını kullanır ve A8, Kısım 11.7'deki blokları hatırlatır.
- A6'dan: Bölüm 10'daki Schur lemması ve yarı basit modüller.
- A4'ten: Bölüm 3'teki karakteristik ve Frobenius dönüşümü ve Kısım 6.4'teki sonlu cisimler. Bu kitabın Kısım 5.7'si, verilen bir polinomun bir kökünü içeren bir cismi, A4, Kısım 2.6'dan kullanır.
- A2'den: Bölüm 10'daki çift doğrusal formlar, kuadratik formlar ve alterne formlar ve Bölüm 12'deki dış kuvvetler. Bu kitabın Kısım 5.7'si, A2, Kısım 4.6'daki ortak özvektörleri kullanır.

Galois teorisine, grup kohomolojisine, cebirsel gruplara ya da projektif geometriye ihtiyacınız yok. Bazı kısımlar bunların adını anar ve hiçbir ispat bunları kullanmaz. Önce @sec:a15-are-you-ready testini çözün. Yaklaşık 60 dakika sürer. Her cevap, o beceriyi öğreten kısmı belirtir, dolayısıyla yanlış bir cevap başlamadan önce neyi okumanız gerektiğini söyler.

## Bir bölüm nasıl ilerler

Her bölümün parçaları aynıdır.

1. Küçük bir grup üzerine bir soru; örneğin mertebesi 168 olan basit grup ya da bir karenin simetrileri üzerine. Olguları elle ya da birkaç satırlık bir programla kontrol edebilirsiniz. Bölüm cevabı açıklar.
2. Hedefler: bölümden sonra neler yapabileceğiniz.
3. Ön koşullar: bölümün kullandığı, bu kitaptaki ve önceki kitaplardaki bölümler.
4. Kısımlar. Genel bir kavram önce bildiğiniz bir grup üzerinde görülür. Sonra tanımlar, tam ispatlarıyla teoremler ve başka örnekler gelir. Uzun bir ispat, sözcüklerle anlatılan planıyla başlar.
5. Hesaplama üzerine bir son kısım. Algoritmaları permütasyonlarla ya da matrislerle çalışır. Bunlar Go dilinde, kitabın kaynağındaki `examples/A15` klasöründe yazılmıştır ve metnin sayılarını kontrol eden testleri vardır.
6. Lean. Lean, bir ispatın her adımını kontrol eden bir bilgisayar programıdır. Kütüphanesi Mathlib'de ilkel etkiler, Burnside teoremiyle birlikte transfer, Frattini alt grubu ve $\mathrm{PSL}_2$'nin en az dört elemanlı her cisim üzerinde basit olduğunun bir ispatı vardır. Hall alt grupları, Fitting alt grubu ve O'Nan-Scott teoremi yoktur, dolayısıyla bu kitabın birçok teoremi orada hâlâ biçimsel bir ispat bekliyor. Her bölümde Lean'de bir alıştırma vardır. F1, Kısım 1.6'dan başlayarak Lean'in nasıl okunacağını öğretir.
7. Her kısmın sonunda “Kendinizi sınayın”: kısa sorular ve cevapları bölümün sonunda.
8. Notlar: fikirlerin tarihçesi, sonraki matematikte nereye vardıkları ve başka kitaplar.
9. Bir özet.
10. Dört basamaklı bir merdiven üzerinde on sekiz alıştırma. Bir yıldız (★) bir kısmın doğrudan kullanımıdır. İki yıldız (★★) bir yöntem seçmeyi ya da iki kısmı birlikte kullanmayı gerektirir. Üç yıldız (★★★) bir fikir gerektirir ve bazılarının ipucu vardır. Dört yıldızlı (★★★★) alıştırma, bölümün programıyla yapılan küçük bir projedir. Her alıştırmanın bir çözümü ya da ipucu vardır.

## Üç tür ifade

Matematik kitaplarının çoğunda her teoremin o kitapta ya da önceki bir kitapta bir ispatı vardır. Bu konu buna izin vermez ve kitap ifadelerini üç türe ayırır.

- Teoremlerin çoğunun burada tam bir ispatı vardır.
- Bazı teoremler ispatsız ifade edilir. Metin bunları “ifade” sözcüğüyle işaretler ve kaynağı belirtir. Sonlu basit grupların sınıflandırılması ile Feit ve Thompson'ın tek mertebeli gruplar teoremi bunların en önemlileridir.
- Bazı teoremler, burada yalnızca ifade edilen bir sonucu varsayar. Varsayım teoremin içinde, sözcüklerle durur. O'Nan-Scott teoreminin, Schreier sanısını varsaymanızı isteyen cümlesi buna örnektir.

Hiçbir ispat, yalnızca ifade edilen bir teoremi sessizce kullanmaz. Demek ki bir teoremin sınıflandırmaya dayanıp dayanmadığını size zaten onun ifadesi söyler. Yalnızca ön baskı olarak var olan bir sonuca iddia denir. Metin onun tarihini verir ve hiçbir ispat onu kullanmaz.

## Nasıl okunur

Her teoremi küçük gruplar üzerinde deneyin. Bunların birkaçı birçok bölümde geri gelir.

- $V_4$ normal alt grubu ve üç Sylow 2-alt grubuyla $S_4$.
- Mertebesi 60 olan $A_5$ ve onun çift örtüsü $\mathrm{SL}_2(5)$.
- En küçük projektif düzlemin yedi noktası ve yedi doğrusu üzerinde etki eden, mertebesi 168 olan $\mathrm{GL}_3(2)$ grubu.
- $S_6$; bir eşleme olmayan bir otomorfizması bulunan tek simetrik grup.
- Sonlu bir cisim üzerindeki bütün $x \mapsto ax + b$ dönüşümlerinin afin grubu.
- Bölüm 1'i açan, on iki kartın iki karıştırmasının grubu. 95 040 elemanı vardır ve adını yalnızca Bölüm 11 söyler.

Üç alışkanlık yardımcı olur. Birincisi, mertebeyi hesaplayın ve onu asal çarpanlarıyla yazın. Hangi teoremin uygulanabileceğine sık sık mertebe karar verir. İkincisi, bir ispatın kullandığı alt grupları, büyükler yukarıda olacak biçimde bir diyagram olarak çizin. Bu kitabın birçok ispatı böyle bir diyagramın çizgileri boyunca adım adım ilerler. Üçüncüsü, bir varsayımın kullanıldığı yeri arayın. İki grubun mertebelerinin aralarında asal olması gerekiyorsa bunların aralarında asal olmadığı ve teoremin geçerli olmadığı bir örnek bulun.

Birçok argüman, mertebesi en küçük olan bir karşı örnek alır. O zaman daha küçük bütün gruplar teoreme uyar ve ispat, ona göre bölüm grubu alınacak bir normal alt grup arar. Böyle bir ispatı okurken karşı örneğin özelliklerini bir liste hâlinde yazın. İspat, listenin iki satırı birbiriyle çeliştiğinde biter.

## Gösterim

Metin başka bir şey söylemedikçe bu kitaptaki bütün gruplar sonludur. Bir grup soldan etki eder ve $gx$, $x$ noktasının $g$ altındaki görüntüsüdür. $x$'in sabitleyeni $G_x$'tir. Komütatör, A3'teki gibi, $[a, b] = aba^{-1}b^{-1}$'dir. $H \le G$, $H$'nin bir alt grup olduğunu, $N \trianglelefteq G$ ise $N$'nin normal olduğunu söyler. $H$'nin indeksi $|G : H|$'dir.

Sonlu gruplar üzerine birçok kitap etkileri sağdan yazar. Orada $x^g$, $x$'in görüntüsüdür, aynı zamanda $g^{-1}xg$ eşleniğidir ve komütatör $a^{-1}b^{-1}ab$'dir. Böyle bir kitabın bir formülünü çevirmek için elemanları olduğu gibi bırakın ve her çarpımı tersten okuyun. O zaman $g^{-1}xg$, $gxg^{-1}$ olur ve o kitabın $[a, b]$ komütatörü bizim $[b, a]$'mız olur.

$p$ ve $q$ harfleri asallardır. Bölüm 8, 9 ve 11'de $q$, $p$ asalının bir kuvvetidir. Bir asallar kümesi $\pi$'dir ve $\pi'$, öbür bütün asalların kümesidir. $O_p(G)$ en büyük normal $p$-alt grup, $O_{p'}(G)$ ise mertebesi $p$ ile aralarında asal olan en büyük normal alt gruptur. $\Phi(G)$ Frattini alt grubu, $F(G)$ Fitting alt grubu, $E(G)$ katman ve $F^*(G) = E(G)F(G)$ genelleştirilmiş Fitting alt grubudur. $\operatorname{Soc}(G)$ sokuldur. Bölüm 10'da $T$, değişmeli olmayan bir basit grup, $T^k$ ise onun $k$ kopyasının bir çarpımıdır.

$D_n$, A3'teki gibi, $2n$ elemanlı dihedral gruptur. $Q_{2^n}$ ve $SD_{2^n}$ için indis mertebedir. $q$ elemanlı cisim $\mathbb{F}_q$'dur ve $\mathrm{GL}_n(q)$, $\mathrm{GL}_n(\mathbb{F}_q)$ yerine yazılır. $\mathrm{GU}_n(q)$ üniter grubunun matrislerinin elemanları $\mathbb{F}_{q^2}$'dedir. “A3, Kısım 5.3” gibi bir gönderme A3'ün bir kısmını gösterir.

## Beş kesim

Bölüm 1 ve 2'den oluşan Kesim I'de kitabın iki dili vardır. Bölüm 1 permütasyon gruplarını bloklarıyla inceler ve Jordan'ın teoremlerini ispatlar. Bunlardan biri, 3-devir içeren bir ilkel grubun alterne grubun tamamını içerdiğini söyler. Bölüm 2, mertebesi asal kuvvet olan grupları ele alır; bunlar bir liste için fazlasıyla çoktur. Büyük bir devirli alt grubu olanları ve ekstra özel grupları betimler.

Bölüm 3-5'ten oluşan Kesim II'de yerel yöntemler vardır. Bölüm 3, bir grubu, mertebesi indeksiyle aralarında asal olan bir normal alt grup üzerinde parçalar ve çözülebilir gruplarda Sylow teoremlerini asal kümelerine genişletir. Bölüm 4 transferi kurar ve Burnside teoremini ispatlar. Bölüm 5, bir Sylow alt grubunun iki elemanının grupta ne zaman eşlenik olduğunu sorar. Alperin teoremi buna birkaç alt grubun normalleyenleriyle cevap verir.

Bölüm 6 ve 7'den oluşan Kesim III normal alt gruplar üzerinedir. Bölüm 6, Thompson'ın, bir Frobenius çekirdeğinin nilpotent olduğunu söyleyen teoremini ispatlar. Bölüm 7, grubun geri kalanını denetleyen genelleştirilmiş Fitting alt grubunu kurar.

Bölüm 8 ve 9'dan oluşan Kesim IV matrislerden basit gruplar kurar. Bölüm 8 $\mathrm{PSL}_n(q)$ gruplarını, Bölüm 9 ise bir alterne, Hermitsel ya da kuadratik formu koruyan grupları ele alır.

Bölüm 10 ve 11'den oluşan Kesim V parçaları bir araya getirir. Bölüm 10 O'Nan-Scott teoremini ispatlar. Bölüm 11 sınıflandırmayı ifade eder, Mathieu gruplarını kurar ve sınıflandırmayı bir plan hâline getiren Brauer-Fowler teoremini ispatlar.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Aşağıdaki yollar daha kısadır. Her yol, kısımlarının kullandığı bütün kısımları içerir ve @fig:a15-chapter-graph resminin programı bunu kısım kısım kontrol eder.

- Dönüm noktasına en kısa yol: Kısım 1.1-1.4, 1.6 ve 2.1-2.3. Sonra Kısım 3.1-3.4, 3.8, 4.1-4.4 ve 4.8 gelir. Son olarak Kısım 7.1-7.5, 7.7 ve 10.1-10.8 gelir.
- Yerel yöntemler: Kısım 1.1-1.3, 1.6, 1.7 ve 2.1-2.5. Sonra Kısım 3.1-3.4, 3.8, 4.1-4.5 ve 4.8 gelir. Son olarak Kısım 5.1-5.8, 6.1-6.6, 6.8 ve 7.1-7.6 gelir.
- Çözülebilir gruplar: Kısım 1.1-1.3, 1.6, 1.7 ve 2.1-2.5 ile Bölüm 3. Sonra Kısım 4.1, 4.2, 4.4, 4.5, 6.1, 6.2, 6.5, 7.1-7.3 ve 7.6 gelir.
- Doğrusal gruplar ve klasik gruplar: Kısım 1.1-1.3, 1.6, 1.7, 2.1-2.3, 3.1 ve 3.8. Sonra Kısım 4.1-4.4, 4.7, 4.8, 7.1-7.5 ve 7.7 gelir. Son olarak Bölüm 8 ve 9 ile Kısım 11.1 ve 11.2 gelir.
- A24 Asimptotik Grup Teorisi'ne giden yol: Bölüm 1 ile Kısım 2.1-2.3, 2.7, 2.9, 3.1-3.4 ve 3.8. Sonra Kısım 4.1-4.4, 4.7, 4.8, 7.1-7.5, 7.7 ve 8.1-8.7 gelir. Son olarak Kısım 9.1-9.4, 9.8, 10.1-10.9, 11.1, 11.2, 11.7 ve 11.8 gelir.
- A26 Lie Tipi Sonlu Grupların Temsilleri'ne giden yol: Kısım 1.1-1.3, 1.6, 1.7, 2.1, 2.2 ve 2.4. Sonra Kısım 4.1-4.4 ve 4.6-4.8 gelir. Sonra Kısım 5.1-5.6, 5.8, 6.1-6.3, 6.8 ve 8.1-8.7 gelir. Son olarak Kısım 9.1-9.8, 11.1, 11.2 ve 11.8 gelir.
- Bir dönemlik bir ders: Kısım 1.1-1.7, 2.1-2.5, 3.1-3.3, 3.5 ve 3.8. Sonra Kısım 4.1-4.4, 4.7, 4.8, 5.1-5.4, 7.1-7.5 ve 8.1-8.4 gelir.
