---
title: "Benzer dik üçgenler: sinüs, kosinüs ve tanjant"
source: content/S19-trigonometry/01-right-triangles/index.md
source_hash: "57cd6e09"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

5 m uzunluğunda bir merdiven bir duvara dayanmış ve yerle $70^\circ$'lik bir açı yapıyor. Merdiven duvarda ne kadar yüksekliğe ulaşır? Pisagor bağıntısı bu soruyu cevaplamaz. Dik üçgenin iki kenarını ister, oysa bizim bildiğimiz yalnızca bir kenar ve bir açıdır. @fig:rtt-opening içindeki üçgeni ölçekli çizip yüksekliği ölçebilirsiniz. Ama o zaman cevap, çizim kadar doğru olur.

::: figure fig:rtt-opening {fig=s19-rtt-opening width=0.7}
Uzunluğu 5 m olan bir merdiven, yerle $70^\circ$'lik açı yaparak bir duvara dayanmıştır. Merdiven, duvar ve zemin bir dik üçgen oluşturur. $h$ yüksekliği bilinmiyor.
:::

$70^\circ$'lik bir açısı olan her dik üçgenin şekli aynıdır. Yalnızca büyüklüğü değişir. Bu yüzden merdivenin ulaştığı yükseklik, uzunluğunun sabit bir kesridir ve bu kesir $70^\circ$'lik açıya aittir. Bu bölümde bu kesirlere ad veriyoruz: bir açının sinüsü, kosinüsü ve tanjantı. Bir hesap makinesi bunları her açı için bilir. Bunlarla bir dik üçgenin bütün kenarlarını ve açılarını, iki parçasından yola çıkarak bulabiliriz.

::: note {for=teachers}
Kısım 1, bir dik üçgenin kenarlarını bir dar açıdan bakarak adlandırır ve S16'daki AA benzerlik kuralıyla kenar oranlarının yalnızca açıya bağlı olduğunu ispatlar. Kısım 2 bir dar açının sinüsünü, kosinüsünü ve tanjantını tanımlar ve $\sin^2 A + \cos^2 A = 1$ eşitliğini Pisagor bağıntısından ispatlar. Kısım 3 bir açının ve onun tümlerinin oranlarını ilişkilendirir, sinüsün ve tanjantın açıyla birlikte arttığını ispatlar. Böylece bir dar açı, oranlarından herhangi biriyle belirlenir. Kısım 4 dik üçgenleri, derece kipindeki bir hesap makinesiyle çözer. Buradaki tanımlar yalnızca dar açılar içindir. Bölüm 4 bunları geniş açılara, Bölüm 5 bütün açılara genişletir ve bu sonraki tanımlar buradakilerle uyumludur.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. bir dik üçgende hipotenüsü ve bir dar açının karşı kenarını ve komşu kenarını adlandırmak;
2. kenar oranlarının neden yalnızca açıya bağlı olduğunu benzer üçgenlerle açıklamak;
3. bir dar açının sinüsünü, kosinüsünü ve tanjantını kenarlardan bulmak, diğer iki oranı da bunlardan birinden bulmak;
4. $\sin(90^\circ - A) = \cos A$ eşitliğini kullanmak ve iki açının oranlarını hesap makinesi olmadan karşılaştırmak;
5. bir dik üçgeni, bir kenardan ve bir parçadan daha yola çıkarak, derece kipindeki bir hesap makinesiyle çözmek.

## Başlamadan önce

S16'dan benzer üçgenler için AA kuralına (@thm:smr-aa), benzer üçgenlerin oranıyla birlikte tanımına (@def:smr-similar), Pisagor bağıntısına (@thm:pyt-similar) ve üçgenin iç açıları toplamına (@thm:pll-angle-sum) ihtiyacınız var. S12'den [[complementary-angles|tümler açıları]] bilmeniz gerekir. Bilimsel bir hesap makinesine ihtiyacınız var ve onu dereceye ayarlamayı bilmelisiniz.
