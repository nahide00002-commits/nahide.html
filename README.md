import pygame

# 1. Başlangıç Kurulumu
pygame.init()
GENISLIK, YUKSEKLIK = 800, 600
ekran = pygame.display.set_mode((GENISLIK, YUKSEKLIK))
pygame.display.set_caption("W-A-S-D Araba Kontrolü")

# 2. Renkler
ASFALT = (40, 40, 40)
ARABA_RENK = (0, 128, 255) # Mavi bir araba
SARI = (255, 200, 0)

# 3. Araba Özellikleri
araba_g, araba_y = 40, 70
x = GENISLIK // 2
y = YUKSEKLIK // 2
hiz = 7

# 4. Oyun Döngüsü
saat = pygame.time.Clock()
calisiyor = True

while calisiyor:
    ekran.fill(ASFALT) # Arka plan rengi

    # Olayları yakala
    for olay in pygame.event.get():
        if olay.type == pygame.QUIT:
            calisiyor = False

    # TUŞ KONTROLLERİ (W-A-S-D)
    tuslar = pygame.key.get_pressed()
    
    if tuslar[pygame.K_w] and y > 0:
        y -= hiz
    if tuslar[pygame.K_s] and y < YUKSEKLIK - araba_y:
        y += hiz
    if tuslar[pygame.K_a] and x > 0:
        x -= hiz
    if tuslar[pygame.K_d] and x < GENISLIK - araba_g:
        x += hiz

    # Orta şerit çizimi (Yol efekti için)
    pygame.draw.rect(ekran, SARI, (GENISLIK//2 - 5, 0, 10, YUKSEKLIK))

    # Arabayı çiz
    pygame.draw.rect(ekran, ARABA_RENK, (x, y, araba_g, araba_y))

    pygame.display.update()
    saat.tick(60) # Saniyede 60 kare

pygame.quit()
