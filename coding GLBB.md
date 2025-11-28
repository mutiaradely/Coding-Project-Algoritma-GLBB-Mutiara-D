import matplotlib.pyplot as plt

print("=== SIMULASI GLBB SEDERHANA ===")
v0 = float(input("Kecepatan awal (m/s): "))
a = float(input("Percepatan (m/s^2): "))
t_total = float(input("Waktu total (s): "))

t = 0
dt = 0.1
waktu, posisi, kecepatan = [], [], []

while t <= t_total:
    x = v0*t + 0.5*a*t**2
    v = v0 + a*t

    waktu.append(t)
    posisi.append(x)
    kecepatan.append(v)

    if x < 0:   # Jika posisi negatif, hentikan
        break

    t += dt

print("\nPosisi akhir:", round(posisi[-1], 2), "m")
print("Kecepatan akhir:", round(kecepatan[-1], 2), "m/s")

plt.subplot(1,2,1)
plt.plot(waktu, posisi); plt.title("Posisi vs Waktu"); plt.grid()

plt.subplot(1,2,2)
plt.plot(waktu, kecepatan); plt.title("Kecepatan vs Waktu"); plt.grid()

plt.tight_layout()
plt.show()
