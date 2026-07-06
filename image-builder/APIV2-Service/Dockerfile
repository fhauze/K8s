# ==========================================
# STAGE 1: Proses Kompilasi Aplikasi (Build)
# ==========================================
# PERBAIKAN UTAMA: Menggunakan 'golang:alpine' agar mendapatkan versi Golang terbaru (1.26+)
FROM golang:alpine AS builder

# Pasang tools tambahan jika diperlukan untuk kompilasi
RUN apk update && apk add --no-cache git ca-certificates tzdata

# Tentukan folder kerja di dalam kontainer build
WORKDIR /app

# Salin file dependency module Go terlebih dahulu
COPY go.mod go.sum ./
RUN go mod download

# Salin seluruh sisa source code aplikasi Golang Anda
COPY . .

# Kompilasi aplikasi menjadi file biner bernama "main"
# RUN CGO_ENABLED=0 GOOS=linux go build -ldflags="-w -s" -o main .
RUN CGO_ENABLED=0 GOOS=linux go build -ldflags="-w -s" -o main ./cmd/api

# ==========================================
# STAGE 2: Image Final untuk Kubernetes (Run)
# ==========================================
FROM alpine:latest

WORKDIR /app

# 1. Masukkan sertifikat SSL dan zona waktu hasil generate dari Stage 1
COPY --from=builder /etc/ssl/certs/ca-certificates.crt /etc/ssl/certs/
COPY --from=builder /usr/share/zoneinfo /usr/share/zoneinfo

# 2. Atur variabel lingkungan default untuk zona waktu Asia/Jakarta (WIB)
ENV TZ=Asia/Jakarta

# 3. MASUKKAN FILE BINER UTAMA dari Stage 1 ke Stage 2
COPY --from=builder /app/main .

# Beritahu port internal yang digunakan oleh aplikasi Golang
EXPOSE 8080

# Jalankan aplikasi biner Golang saat kontainer dinyalakan di Kubernetes
CMD ["./main"]