---
title: Notlar
source: content/N1-calculus/13-numerical/notes.md
source_hash: "84fc7ccc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Newton, 1669 tarihli De analysi el yazmasında $x^3 - 2x - 5 = 0$ denklemini çözdü: 2 başlangıç değerinden yola çıkarak $x = 2 + q$ yazdı, $q$ cinsinden birinci dereceden terimleri tuttu ve değişken değiştirmeyi yeni polinomla tekrarladı [@ypma1995]. Joseph Raphson 1690'da daha basit bir biçim yayımladı. Bu biçim her adımda özgün polinomla çalışıyordu [@ypma1995]. İkisi de türev kullanmadı. Thomas Simpson 1740'ta yöntemi fluksiyonlarla (fluxions) genel denklemler için verdi. Bu yüzden @eq:num-newton biçimi ona aittir [@oconnor2005s; @ypma1995]. Buna karşılık @def:simpson-rule içindeki kural Simpson'dan eskidir: kendisinin de söylediği gibi onu Newton'dan öğrenmiştir [@oconnor2005s].

Stefan Banach, büzülme dönüşümü teoremini 1922 tarihli tez makalesinde, aynı makalenin tanımladığı tam normlu uzaylar için ispatladı [@banach1922]. @thm:contraction-fixed-point onun bir aralık için özel hâlidir.

Lewis Fry Richardson, 1911'de bir taş duvar barajındaki gerilmeleri iki ızgara boyutuyla hesapladı ve baştaki hata terimini ortadan kaldırdı [@richardson1911]. 1927'de J. Arthur Gaunt ile birlikte yöntemi genel olarak “limite ertelenmiş yaklaşım” (the deferred approach to the limit) diye tanımladı [@richardson1927]. Werner Romberg, tekrarlanan ekstrapolasyonu 1955'te bir tablo olarak düzenledi. Huygens bu fikri 1654'te $\pi$ için bulduğu sınırları iyileştirmek amacıyla kullanmıştı [@oconnor2013r].

@def:num-float içindeki kayan noktalı sayılar, hemen hemen bütün bilgisayarların izlediği 1985 tarihli IEEE 754 standardındaki sayılardır. Ondan önce her bilgisayar markasının kendi aritmetiği vardı [@goldberg1991; @higham2002].

## Buradan nereye

Bölüm 14 ve 15, fonksiyonların limitlerini ve kuvvet serilerini inceler. Orada Taylor polinomları bir hesaplama yöntemi olur ve kalanları, bu bölümün ispatladığı türden hata sınırlarıdır. Bölüm 16, $\exp$, $\ln$, $\sin$ ve $\cos$ fonksiyonlarını tanımlar ve bu bölümün yöntemleri onların değerlerini hesaplar. Bölüm 17, diferansiyel denklemlerin yaklaşık çözümlerini bir adım uzunluğu ve bir yakınsama mertebesiyle, adım adım kurar.

Pürüzsüz bir periyodik fonksiyonda, tam bir periyot üzerinde Euler-Maclaurin formülünün terimleri birbirini götürür ve yamuk kuralı $h$'nin her kuvvetinden daha hızlı yakınsar [@trefethen2014]. Gauss kuadratürü, bir aralık üzerindeki pürüzsüz fonksiyonlar için aynı hıza ulaşır [@trefethen2019]. Sayısal analiz üzerine olan C1 cildi bu kuralları ve algoritmaların bütünündeki yuvarlama hatalarını ele alır.

## Başka kitaplar

Süli ve Mayers [@suli2003], tam ispatlar içeren, sayısal analize giriş niteliğinde bir ders kitabıdır. Higham [@higham2002], yuvarlama hataları konusunda başvuru kaynağıdır. Ortega ve Rheinboldt [@ortega2000], Newton yöntemini çok değişkenli durumda, @exr:num-kantorovich içindeki Kantorovich teoremiyle birlikte ele alır.
