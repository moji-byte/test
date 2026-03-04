# Test Repo
tugas 1 deteksi anomali data
  1. SELECT * 
FROM pasien
WHERE no_bpjs IS NULL;

2. SELECT no_bpjs, COUNT(*) AS jumlah
FROM pasien
WHERE no_bpjs IS NOT NULL
GROUP BY no_bpjs
HAVING COUNT(*) > 1;

3. SELECT *
FROM pasien
WHERE tgl_lahir > CURDATE();

2. tugas 2 perbaikan n-1 quary
   -solusi egader loading
   UPDATE pasien
SET tgl_lahir = '2000-01-01'
WHERE tgl_lahir > CURDATE();
- solusi sql murni
  UPDATE pasien p
JOIN (
    SELECT MIN(id_pasien) AS id_keep, no_bpjs
    FROM pasien
    WHERE no_bpjs IS NOT NULL
    GROUP BY no_bpjs
    HAVING COUNT(*) > 1
) d ON p.no_bpjs = d.no_bpjs
SET p.no_bpjs = NULL
WHERE p.id_pasien <> d.id_keep;

tugas 3 query laporan agresi
SELECT
    d.nama_dokter,
    COUNT(DISTINCT rm.id_pasien) AS jumlah_pasien_unik,
    COUNT(rm.id_rm) AS total_kunjungan,
    SUM(rm.biaya) AS total_biaya
FROM rekam_medis rm
JOIN dokter d ON rm.id_dokter = d.id_dokter
GROUP BY d.id_dokter, d.nama_dokter
ORDER BY total_biaya DESC;

tugas 4
1. DELETE p1
FROM pasien p1
JOIN pasien p2
  ON p1.no_bpjs = p2.no_bpjs
  AND p1.id_pasien > p2.id_pasien;

2. ALTER TABLE pasien
ADD CONSTRAINT unique_no_bpjs UNIQUE (no_bpjs);

ALTER TABLE pasien
ADD CONSTRAINT chk_tgl_lahir
CHECK (tgl_lahir <= CURDATE());

3.CREATE INDEX idx_id_pasien
ON rekam_medis(id_pasien);

TUGAS 5 
DELIMITER //

CREATE PROCEDURE tambah_pasien(
    IN p_nama VARCHAR(100),
    IN p_tgl_lahir DATE,
    IN p_no_bpjs VARCHAR(20),
    IN p_status_aktif TINYINT,
    OUT p_pesan VARCHAR(255)
)
BEGIN

    IF p_tgl_lahir > CURDATE() THEN
        SET p_pesan = 'tgl_lahir tidak valid';
    ELSEIF EXISTS (
        SELECT 1 FROM pasien WHERE no_bpjs = p_no_bpjs
    ) THEN
        SET p_pesan = 'no_bpjs sudah terdaftar';
    ELSE
        INSERT INTO pasien(nama, tgl_lahir, no_bpjs, status_aktif)
        VALUES(p_nama, p_tgl_lahir, p_no_bpjs, p_status_aktif);

        SET p_pesan = 'pasien berhasil ditambahkan';
    END IF;

END //

DELIMITER ;
