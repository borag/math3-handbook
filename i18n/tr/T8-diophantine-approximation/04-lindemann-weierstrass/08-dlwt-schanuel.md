---
title: Schanuel sanısı
source: content/T8-diophantine-approximation/04-lindemann-weierstrass/08-dlwt-schanuel.md
source_hash: "c10fe82c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$e$ ve $\pi$ cebirsel bağımsız mıdır? Bu bölümün teoremi cebirsel üsleri ele alır. $e^{i\pi} = -1$ eşitliğinde üs aşkın, değer ise cebirseldir. Schanuel bütün üsler için bir önerme ortaya attı. Bu önerme, $e^{z+w} = e^ze^w$ eşitliğinden çıkanlar dışında hiçbir bağıntının bulunmadığını söyler.

::: remark rem:dlwt-schanuel (Sanının ifadesi)
Şu önermeye **Schanuel sanısı** (Schanuel's conjecture) denir. $z_1, \dots, z_n$, $\mathbb{Q}$ üzerinde doğrusal bağımsız karmaşık sayılar olsun. O zaman $2n$ sayının, yani $z_1, \dots, z_n, e^{z_1}, \dots, e^{z_n}$ sayılarının en az $n$ tanesi $\mathbb{Q}$ üzerinde cebirsel bağımsızdır.
:::

Lang bunu 1966 tarihli kitabında yayımladı [@lang1966, Bölüm III]. İki durum bilinmektedir ve her ikisi de bu bölümün sonuçlarıdır. Bütün $z_i$ sayıları cebirselse, bu @thm:dlwt-independence teoremidir. $n = 1$ için sanı, $z \neq 0$ olduğunda $z$ ile $e^z$ sayılarından en az birinin cebirsel olmadığını söyler ve bu @prop:dlwt-graph önermesidir.

2026-12-24 tarihindeki durum biraz özen ister. 9 Aralık 2026 tarihli bir ön baskı, sanının tamamının bir ispatını verdiğini ileri sürüyor [@openai2026j]. Ön baskıyla birlikte Lean'de bir ispat da veriliyor. Lean ispatının bağımsız kontrolleri başarıyla sonuçlandı [@sutherland2026schanuel]. Bunlar, biçimsel önermenin alışılmış aksiyomlardan çıktığını gösteriyor. O gün ispatın hakem denetiminden geçmiş bir anlatımını bulamadık. Bu yüzden önermeyi bir sanı olarak ele alıyoruz ve bu kitabın ispatladığı hiçbir şey ona dayanmıyor. Aşağıdaki sonuçlarda o, bir varsayım olarak yer alır.

## Sanıdan neler çıkardı

::: proposition prop:dlwt-conditional (Sanının sonuçları) {lean="none: a conditional statement"}
Schanuel sanısının doğru olduğunu varsayalım.

1. $e$ ve $\pi$ sayıları $\mathbb{Q}$ üzerinde cebirsel bağımsızdır.
2. Beş sayı, yani $e$, $\pi$, $e^\pi$, $\log2$ ve $2^{\sqrt2}$, $\mathbb{Q}$ üzerinde cebirsel bağımsızdır.
:::

Yapılacak iş, $z_i$ sayılarını seçmek ve bunların doğrusal bağımsız olduğunu göstermektir. Ondan sonra sayarız. Şunu kullanırız: $m$ sayının ürettiği cisim üzerinde cebirsel olan bir cisim, $m$ tane cebirsel bağımsız sayı içeriyorsa, bu $m$ sayı cebirsel bağımsızdır (@thm:aclo-degree-invariant).

::: proof
(1) $z_1 = 1$ ve $z_2 = i\pi$ alalım. Biri gerçektir, öbürü değildir ve her ikisi de sıfırdan farklıdır, bu yüzden $\mathbb{Q}$ üzerinde doğrusal bağımsızdırlar. $1$, $i\pi$, $e$, $-1$ sayılarının ikisi cebirsel bağımsızdır. Dördü de $\mathbb{Q}(e, \pi)$ üzerinde cebirseldir. O hâlde $e$ ve $\pi$ cebirsel bağımsızdır.

(2) Önce $z_1 = \log2$ ve $z_2 = i\pi$ alalım. Madde 1'deki gibi, $\log2$, $i\pi$, $2$, $-1$ sayılarının ikisi cebirsel bağımsızdır, bu yüzden $\log2$ ve $\pi$ de öyledir. O zaman bunlar $\overline{\mathbb{Q}}$ üzerinde de cebirsel bağımsızdır.

Şimdi beş sayıyı, yani $1$, $i\pi$, $\pi$, $\log2$, $\sqrt2\log2$ sayılarını alalım. Rasyonel katsayılı bir bileşimin sıfır olduğunu varsayalım. Sanal kısım, $i\pi$'nin katsayısının $0$ olduğunu gösterir. Geriye kalan $a + b\pi + (c + d\sqrt2)\log2 = 0$ biçimindedir. Bu, $\pi$ ile $\log2$ arasında cebirsel katsayılı bir polinom bağıntısıdır. O hâlde $a = b = 0$ ve $c + d\sqrt2 = 0$ olur, dolayısıyla $c = d = 0$ bulunur. Beş sayı doğrusal bağımsızdır. Bunların üstelleri $e$, $-1$, $e^\pi$, $2$, $2^{\sqrt2}$ sayılarıdır. On sayının hepsi $\mathbb{Q}(e, \pi, e^\pi, \log2, 2^{\sqrt2})$ üzerinde cebirseldir ve bunların beşi cebirsel bağımsızdır. O hâlde beş üreteç de cebirsel bağımsızdır.
:::

@fig:dlwt-map bunu, yayımlanmış bir ispatı olan sonuçlarla karşılaştırır. Beş sayının her biri, bu bölüm ya da Bölüm 5 gereğince aşkındır. Nesterenko 1996'da $\pi$ ve $e^\pi$ sayılarının cebirsel bağımsız olduğunu ispatladı [@nesterenko1996].

::: figure fig:dlwt-map {fig=t8-dlwt-map width=0.85}
Beş sayı. Dolu kutular: bu bölüm gereğince aşkın. Boş kutular: Bölüm 5 gereğince aşkın. Düz çizgi, yayımlanmış bir teorem gereğince cebirsel bağımsız olan ikiliyi birleştirir. Kesikli çizgiler, Schanuel sanısı doğruysa bağımsız olan ikilileri gösterir.
:::

::: example ex:dlwt-sum-product ($e$ ile $\pi$'nin toplamı ve çarpımı)
$e$ ve $\pi$ sayıları $x^2 - (e + \pi)x + e\pi$ polinomunun kökleridir. $e + \pi$ ve $e\pi$ sayılarının her ikisi de cebirsel olsaydı, kökler de cebirsel olurdu (@prop:aclo-qbar-closed). O hâlde $e + \pi$ ve $e\pi$ sayılarının en az biri aşkındır ve bu ispat hangisinin aşkın olduğunu söylemez. Schanuel sanısı altında her ikisi de aşkındır, çünkü $e$ ve $\pi$ hiçbir polinom denklemini sağlamaz. 2026-12-24 tarihinde, $e + \pi$'nin irrasyonel olduğunun hakem denetiminden geçmiş bir ispatını bilmiyorduk.
:::

::: check chk:dlwt-schanuel
1. Sanı $z_1 = 1$ ve $z_2 = \sqrt2$ için ne söyler ve bu biliniyor mu?
2. $z_i$ sayıları neden doğrusal bağımsız olmalıdır? $z_1 = i\pi$, $z_2 = 2i\pi$ ile deneyin.
3. Sanının doğru olduğunu varsayın. $\log\pi$'nin aşkın olduğunu gösterin. ($z_1 = i\pi$, $z_2 = \log\pi$ kullanın.)
:::
