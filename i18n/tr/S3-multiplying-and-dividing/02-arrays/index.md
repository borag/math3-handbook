---
title: "Satırlar ve sütunlar: dizilimler"
source: content/S3-multiplying-and-dividing/02-arrays/index.md
source_hash: "b5fb83ff"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sınıf, bir gösteri için sandalyeleri diziyor. Canan sandalyeleri satırlara koyuyor: @fig:arr-opening içindeki gibi 3 satır var ve her satırda 5 sandalye var. Eren soruyor: “Kaç sandalye var?” Canan sandalyeleri tek tek saymıyor. Satırlara bakıyor. “Her satır 5'lik bir grup. 3 satır var. O hâlde 5, 10, 15 sayarım.”

::: figure fig:arr-opening {fig=s3-arr-opening width=0.8}
Gösteri için sandalyeler: 5'er sandalyelik 3 satır.
:::

Satırlar ve sütunlar hâlinde duran nesneleri saymak kolaydır, çünkü her satır eşit bir gruptur. Bu bölümde satırları ve sütunları görmeyi ve bunları bir çarpma olarak yazmayı öğreneceksiniz.

## Hedefler

Bu bölümde şunları öğreneceksiniz:

- bir dizilimi, satırlar ve sütunlar hâlinde olmayan nesnelerden ayırt etmek;
- bir dizilimi çarpma olarak yazmak ve toplamda kaç tane olduğunu bulmak;
- bir dizilimi satırlarına ve sütunlarına göre saymak;
- elinizdeki sayma pullarıyla dizilimler yapmak;
- kareli kâğıda karelerden dizilimler çizmek.

## Başlamadan önce

Eşit grupları biliyorsunuz (@sec:same-size-groups) ve onları çarpı işaretiyle yazabiliyorsunuz (@sec:times-sign). Bir çarpımı bulmak için adım adım sayabiliyorsunuz (@sec:count-the-groups).

::: note {for=parents}
Dizilim, düz satırlara ve sütunlara yerleştirilmiş eşit gruplardır. Çarpmanın en iyi resmidir ve kitap onu tekrar tekrar kullanır. Çarpım tablolarında, Bölüm 4'teki yer değiştirme kuralında, Bölüm 8'deki büyük sayılarda ve Bölüm 9'daki alanda yeniden karşımıza çıkar. Burada “5'erli 3 satır”, $3 \times 5$ demektir: önce satır sayısı gelir. Sık yapılan hatalar, satırları ve sütunları nesnelerin kendileriymiş gibi saymak ve bir köşeyi iki kez saymaktır. Nasıl yardım edebilirsiniz: evde dizilimler arayın (yumurta kutusu, pencere, kek kalıbı, çikolata tableti) ve “Kaç satır var? Her satırda kaç tane var?” diye sorun.
:::
