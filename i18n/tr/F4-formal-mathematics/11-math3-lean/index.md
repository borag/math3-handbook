---
title: math3-lean nasıl kurulur, kitaba nasıl bağlanır ve nasıl denetlenir
source: content/F4-formal-mathematics/11-math3-lean/index.md
source_hash: "708a7b00"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu serinin ciltleri tanımlarını ve teoremlerini Markdown ile yazar, bunları ayrı bir Lean projesi ispatlar. Bu proje math3-lean'dir. Bölüm 10 büyük projelere dışarıdan baktı. Bu bölüm birine içeriden bakar. Dosyaların düzenini, her Lean bildiriminin kitabın bir etiketine bağını, bağları denetleyen programları ve Lean ile Mathlib'in tek bir sürümüne sabitlenmeyi gösterir. @fig:m3l-opening içindeki resim fikri gösterir.

::: figure fig:m3l-opening {fig=f4-m3l-opening width=1.0}
El kitabı ile math3-lean arasındaki üç bağ. Solda, A1 Doğrusal Cebir'in etiketleri, Markdown içinde göründükleri gibi. Sağda, aynı etiketleri taşıyan Lean bildirimleri. `bookexport` programı bağları `book.json` içinde toplar ve el kitabının `EDITION` dosyası, kitabın kullandığı math3-lean commit'ini sabitler. Bütün adlar bu commit'ten gelir.
:::

Kısım 11.1 kütüphanelerin düzenini gösterir. Kısım 11.2 bir bağı ve onu kuran `book` özniteliğini tanımlar. Kısım 11.3 her değişiklikte çalışan denetimleri verir. Kısım 11.4 araç zincirinin sabitlenmesini ve Mathlib'in yeni bir sürümünün neleri bozduğunu açıklar. Kısım 11.5 bir önermeyi ve bir alıştırmayı kitaptan Lean'e ve geri izler.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- kitaptaki bir önermenin Lean bildirimini dosyası, satırları ve durumuyla bulmak;
- `lakefile.toml`, `volumes.json` ve `book.json` içindeki bir girdiyi okumak;
- bir bildirimi bir etikete bağlamak ve `checkaxioms` ile `checkimports` programlarının neleri reddettiğini söylemek;
- bir araç zinciri sabitlemesini açıklamak ve Mathlib bir lemmanın adını değiştirdikten sonra bir dosyayı düzeltmek;
- math3-lean biçiminde bir alıştırma taslağı ve çözümü yazmak.

## Ön koşullar

Bu kitabın Bölüm 1 ile 5 arasına ihtiyacınız var: `sorry` ve `#print axioms` (@def:ide-sorry), standart aksiyomlar (@def:tac-standard-axioms), ad alanları ve Mathlib'in içe aktarma çizgesi (@def:mlib-import-graph). Bölüm 10 yardımcı olur ama bu bölüm onu kullanmaz. Alıştırmaları Lean'de çalıştırmak için math3-lean'in bir kopyasına ve Mathlib önbelleği için yaklaşık 5 GB disk alanına ihtiyacınız var.
