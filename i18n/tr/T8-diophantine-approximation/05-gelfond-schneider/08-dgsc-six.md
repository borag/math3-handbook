---
title: Altı üstel
source: content/T8-diophantine-approximation/05-gelfond-schneider/08-dgsc-six.md
source_hash: "79cc5e2d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hangi $t$ gerçek sayıları için $2^t$, $3^t$ ve $5^t$ sayılarının hepsi tam sayıdır? Pozitif tam sayılar ve $0$ bu özelliğe sahiptir. Başkaları var mıdır? Üç koşuldan biri yeterli değildir: $t = \log_23$ için $2^t = 3$ sayısı bir tam sayıdır. Gelfond ve Schneider'in teoremi bu soruyu karara bağlamaz, çünkü yalnızca cebirsel $t$'den söz eder.

::: theorem thm:dgsc-six (Altı üstel teoremi, ispatsız) {lean="none: not in Mathlib"}
$x_1, x_2$, $\mathbb{Q}$ üzerinde doğrusal bağımsız karmaşık sayılar olsun ve $y_1, y_2, y_3$, $\mathbb{Q}$ üzerinde doğrusal bağımsız karmaşık sayılar olsun. O zaman altı $e^{x_iy_j}$ sayısından en az biri aşkındır.
:::

Siegel, **altı üstel teoremi**ni (six exponentials theorem) biliyordu. Lang [@lang1966] ve Ramachandra [@ramachandra1968] ispatlar yayımladı. Bu teoremi sonraki hiçbir ispatta kullanmıyoruz. Yöntem @sec:dgsc-proof kısmındaki yöntemdir: çok sayıda sıfırı olan bir yardımcı fonksiyon ve onun sıfır olmadığı ilk nokta. @exr:dgsc-six-proof bir ispat boyunca adım adım yol gösterir.

::: proposition prop:dgsc-three-primes (Üç kuvvet) {lean="none: it rests on a stated theorem"}
Altı üstel teoremi gereğince: $t$ bir gerçek sayıysa ve $2^t$, $3^t$, $5^t$ tam sayıysa, $t$ bir tam sayıdır.
:::

::: proof
$t$'nin irrasyonel olduğunu varsayalım. O zaman $x_1 = 1$ ve $x_2 = t$, $\mathbb{Q}$ üzerinde doğrusal bağımsızdır. $y_j = \log2, \log3, \log5$ sayıları $\mathbb{Q}$ üzerinde doğrusal bağımsızdır, çünkü $2^a3^b5^c = 1$ eşitliği, $a, b, c$ tam sayılarıyla, $a = b = c = 0$ verir. Altı $e^{x_iy_j}$ sayısı $2, 3, 5, 2^t, 3^t, 5^t$ sayılarıdır. Bunlar tam sayıdır ve bu, @thm:dgsc-six ile çelişir.

Demek ki en sade biçimde $t = p/q$ olur, burada $q \geq 1$. $N = 2^t$ tam sayısı $N^q = 2^p$ eşitliğini sağlar. Öyleyse $jq = p$ olmak üzere $N = 2^j$ olur ve $q$, $p$'yi böler. Dolayısıyla $q = 1$.
:::

@fig:dgsc-exponentials bu sayıları iki satırlı ve üç sütunlu bir tablo olarak gösterir.

::: figure fig:dgsc-exponentials {fig=t8-dgsc-exponentials width=0.75}
$x = (1, t)$ ve $y = (\log2, \log3, \log5)$ için altı $e^{x_iy_j}$ sayısı. Teorem gereğince, $t$ irrasyonelse bunların hepsi birden cebirsel olamaz. Kesikli çerçeve, aşağıdaki sanının dört sayısını içerir.
:::

## Dört üstel

İki kuvvet yeterli midir? İspat $2 \times 3$ biçimine ihtiyaç duyar: sıfırların sayısı fonksiyonun büyümesine üstün gelmelidir ve $2 \times 2$ biçimi için bu ikisi eşittir.

::: remark rem:dgsc-four (Dört üstel üzerine sanı)
Sanı şunu söyler: $x_1, x_2$, $\mathbb{Q}$ üzerinde doğrusal bağımsızsa ve $y_1, y_2$, $\mathbb{Q}$ üzerinde doğrusal bağımsızsa, dört $e^{x_iy_j}$ sayısından en az biri aşkındır. Bundan, $2^t$ ve $3^t$ tam sayıysa $t$'nin bir tam sayı olduğu sonucu elde edilirdi. Alaoglu ve Erdős bu soruyla iki asal için 1944'te karşılaştı [@alaoglu1944].
:::

2026-12-24 tarihindeki durum şudur. Bildiğimiz hakemli literatürde sanı çözülmemiştir. Bu sanı, Schanuel sanısının bir sonucu olurdu (@rem:dlwt-schanuel). 9 Aralık 2026 tarihli bir ön baskı, Schanuel sanısının ve dört üstel sanısının ispatlarını verdiğini iddia ediyor [@openai2026j]. Ön baskıyla birlikte Lean'de bir ispat da sunuluyor ve Lean ispatının bağımsız kontrolleri başarıyla sonuçlandı [@sutherland2026schanuel]. O gün hakemli bir anlatım bulamadık. Bu yüzden önermeyi bir sanı olarak ele alıyoruz ve bu kitaptaki hiçbir ispat ona dayanmıyor.

::: check chk:dgsc-six
1. $2^\pi$, $3^\pi$ ve $5^\pi$ sayılarının hepsinin birden cebirsel olmadığını teoremle gösterin.
2. $t = \log_23$ olsun, böylece $2^t = 3$ olur. Teorem $3^t$ ve $5^t$ hakkında ne söyler?
3. $y_j$ sayıları neden doğrusal bağımsız olmalıdır? $x = (1, \log_23)$ ve $y = (\log2, 2\log2, 3\log2)$ ile deneyin.
:::
