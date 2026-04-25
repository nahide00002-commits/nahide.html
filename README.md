import pygame

# 1. Pygame'i başlat
pygame.init()

# 2. Ekran Ayarları
genislik, yukseklik = 800, 600
ekran = pygame.display.set_mode((genislik, yukseklik))
pygame.display.set_caption("Basit Araba Oyunu")

# 3. Renkler ve Değişkenler
BEYAZ = (255, 255, 255)
KIRMIZI = (255, 0, 0)
SIYAH = (0, 0, 0)

araba_genislik = 50
araba_yukseklik = 80
araba_x = genislik // 2
araba_y = yukseklik - 100
hiz = 5

# 4. Oyun Döngüsü
calisiyor = True
saat = pygame.time.Clock()

while calisiyor:
    # Arka planı temizle
    ekran.fill(SIYAH)

    # Olay kontrolü (Kapatma tuşu vb.)
    for olay in pygame.event.get():
        if olay.get_type() == pygame.QUIT:
            calisiyor = False

    # Tuş kontrolü
    tuslar = pygame.key.get_pressed()
    if tuslar[pygame.K_LEFT] and araba_x > 0:
        araba_x -= hiz
    if tuslar[pygame.K_RIGHT] and araba_x < genislik - araba_genislik:
        araba_x += hiz
    if tuslar[pygame.K_UP] and araba_y > 0:
        araba_y -= hiz
    if tuslar[pygame.K_DOWN] and araba_y < yukseklik - araba_yukseklik:
        araba_y += hiz

    # Arabayı çiz (Şimdilik kırmızı bir dikdörtgen)
    pygame.draw.rect(ekran, KIRMIZI, (araba_x, araba_y, araba_genislik, araba_yukseklik))

    # Ekranı güncelle
    pygame.display.flip()
    saat.tick(60) # FPS sabitleme

pygame.quit()
