# SistemAkademik

A role-based school academic and attendance web application built with native PHP, MySQL (`mysqli`), and Bootstrap 5.3.3. It separates workflows into three roles (`admin`, `guru`, and `siswa`) for account registration, daily attendance sessions, and student grade entry and lookup.

![SistemAkademik login screen](docs/screenshots/login.png)

## Features by Role

- Authentication (`view/login.php`, `controller/proses_login.php`, `controller/controll_logout.php`): email and password login using prepared statements, `password_verify()`, `session_regenerate_id(true)`, and role-based redirects.
- Admin panel (`view/admin/`): register teachers (`add_guru_view.php`, with email and NIP duplicate checks), register students (`add_siswa_view.php`, with email and NISN duplicate checks), open attendance sessions targeted at `murid`, `guru`, or `semua` (`open_presensi_view.php`), view active session participant counts, and close active sessions (`presensi_end_controller.php`).
- Teacher panel (`view/guru/`): view active attendance sessions targeted at `guru` or `semua` with status-colored cards (`hadir`, `izin`, `sakit`, `alpha`), submit attendance once per session, enter grades (`0` to `100`) per student and subject (`input_nilai_view.php`, `form_input_nilai_view.php`), and filter recorded grades by student name (`data_nilai_view.php`).
- Student panel (`view/siswa/`): view active attendance sessions targeted at `murid` or `semua`, submit attendance once per session (`presensi_view.php`, `form_presensi_view.php`), and view subject grades (`lihat_nilai.php`).

## Screenshots

### Admin Panel

![Admin dashboard with sidebar navigation](docs/screenshots/admin-dashboard.png)

![Add User screen with links to register teachers and students](docs/screenshots/admin-add-user.png)

![Open Attendance form and active session status panel](docs/screenshots/admin-open-presensi.png)

### Teacher Panel

![Teacher dashboard with cards for attendance, grade input, and grade list](docs/screenshots/guru-dashboard.png)

![Student grades table with search and reset controls](docs/screenshots/guru-data-nilai.png)

### Mobile Layout (390x844)

| Login View | Teacher Dashboard |
| :---: | :---: |
| <img src="docs/screenshots/mobile-login.png" alt="SistemAkademik mobile login screen at 390x844" width="280" /> | <img src="docs/screenshots/mobile-guru-dashboard.png" alt="SistemAkademik mobile teacher dashboard with offcanvas menu button" width="280" /> |

## Tech Stack

| Layer | Technology | Version / Source |
| --- | --- | --- |
| Backend | PHP (`mysqli`) | Tested on PHP `8.3.31` |
| Database | MySQL | Tested on MySQL `8.0.30` (`sistem_akademik`) |
| UI Framework | Bootstrap (CDN) | `5.3.3` |
| Icons | Bootstrap Icons (CDN) | `1.11.3` |

## Project Structure

```text
SistemAkademik/
|-- config/
|   `-- db.php                              # mysqli connection (localhost, root, sistem_akademik)
|-- controller/
|   |-- add_guru_controller.php
|   |-- add_siswa_controller.php
|   |-- controll_logout.php
|   |-- get_nilai_controller.php
|   |-- get_presensi_controller.php
|   |-- get_presensi_guru_controller.php
|   |-- get_presensi_siswa_controller.php
|   |-- get_siswa_controller.php
|   |-- input_nilai_controller.php
|   |-- insert_nilai_controller.php
|   |-- lihat_nilai_controller.php
|   |-- presensi_controller.php
|   |-- presensi_end_controller.php
|   |-- proses_login.php
|   `-- save_form_presensi_controller.php
|-- docs/
|   `-- screenshots/                        # Desktop (1440x900) and mobile (390x844) captures
|-- layout/
|   |-- footer.php
|   |-- header.php
|   |-- sidebar.php                         # Admin sidebar
|   |-- sidebar_guru.php                    # Teacher sidebar + mobile offcanvas
|   `-- sidebar_siswa.php                   # Student sidebar + mobile offcanvas
|-- view/
|   |-- admin/
|   |   |-- add_guru_view.php
|   |   |-- add_siswa_view.php
|   |   |-- add_user_view.php
|   |   |-- dashboard_admin_view.php
|   |   `-- open_presensi_view.php
|   |-- guru/
|   |   |-- dashboard_guru_view.php
|   |   |-- data_nilai_view.php
|   |   |-- form_input_nilai_view.php
|   |   |-- form_presensi_guru_view.php
|   |   |-- input_nilai_view.php
|   |   `-- presensi_guru_view.php
|   |-- siswa/
|   |   |-- dashboard_siswa_view.php
|   |   |-- form_presensi_view.php
|   |   |-- lihat_nilai.php
|   |   `-- presensi_view.php
|   `-- login.php
`-- index.php                               # Currently empty (0 bytes)
```

## Database Setup

The repository does not include a `.sql` migration file. Based on `config/db.php` and the local `sistem_akademik` database used during testing, create the database and tables below before running the app (plus `admin` and `guru_mapel` if matching the full local schema):

```sql
CREATE DATABASE sistem_akademik;
USE sistem_akademik;

CREATE TABLE users (
  id INT NOT NULL AUTO_INCREMENT,
  email VARCHAR(100) DEFAULT NULL,
  password VARCHAR(255) DEFAULT NULL,
  role ENUM('guru','siswa','admin') DEFAULT 'siswa',
  PRIMARY KEY (id),
  UNIQUE KEY users_email_unique (email)
);

CREATE TABLE admin (
  id INT NOT NULL AUTO_INCREMENT,
  user_id INT NOT NULL,
  nip INT DEFAULT NULL,
  nama VARCHAR(100) DEFAULT NULL,
  PRIMARY KEY (id),
  CONSTRAINT FK_id_admin FOREIGN KEY (user_id) REFERENCES users (id)
    ON DELETE CASCADE ON UPDATE CASCADE
);

CREATE TABLE guru (
  id INT NOT NULL AUTO_INCREMENT,
  user_id INT NOT NULL,
  nip INT NOT NULL,
  nama VARCHAR(100) DEFAULT NULL,
  PRIMARY KEY (id),
  UNIQUE KEY nip_guru (nip),
  CONSTRAINT FK_id_guru FOREIGN KEY (user_id) REFERENCES users (id)
    ON DELETE CASCADE
);

CREATE TABLE siswa (
  id INT NOT NULL AUTO_INCREMENT,
  user_id INT NOT NULL,
  nisn INT DEFAULT NULL,
  nama VARCHAR(100) DEFAULT NULL,
  Kelas VARCHAR(10) DEFAULT NULL,
  PRIMARY KEY (id),
  CONSTRAINT FK_id_siswa FOREIGN KEY (user_id) REFERENCES users (id)
    ON DELETE CASCADE ON UPDATE CASCADE
);

CREATE TABLE mata_pelajaran (
  id INT NOT NULL AUTO_INCREMENT,
  nama VARCHAR(50) DEFAULT NULL,
  PRIMARY KEY (id)
);

CREATE TABLE guru_mapel (
  id INT NOT NULL AUTO_INCREMENT,
  guru_id INT NOT NULL,
  mapel_id INT NOT NULL,
  PRIMARY KEY (id),
  UNIQUE KEY unik_guru_mapel (guru_id, mapel_id),
  FOREIGN KEY (guru_id) REFERENCES guru (id) ON DELETE CASCADE ON UPDATE CASCADE,
  FOREIGN KEY (mapel_id) REFERENCES mata_pelajaran (id) ON DELETE CASCADE ON UPDATE CASCADE
);

CREATE TABLE nilai (
  id INT NOT NULL AUTO_INCREMENT,
  siswa_id INT NOT NULL,
  guru_id INT NOT NULL,
  mapel_id INT NOT NULL,
  jenis_nilai ENUM('tugas','harian','uts','uas') NOT NULL,
  nilai INT NOT NULL,
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (id),
  FOREIGN KEY (guru_id) REFERENCES guru (id),
  FOREIGN KEY (mapel_id) REFERENCES mata_pelajaran (id),
  FOREIGN KEY (siswa_id) REFERENCES siswa (id)
);

CREATE TABLE presensi (
  id INT NOT NULL AUTO_INCREMENT,
  judul VARCHAR(100) DEFAULT NULL,
  target ENUM('guru','murid','semua') DEFAULT NULL,
  tanggal DATE DEFAULT NULL,
  jam_dibuka TIME DEFAULT NULL,
  keterangan TEXT,
  status ENUM('aktif','ditutup') DEFAULT 'aktif',
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (id)
);

CREATE TABLE presensi_detail (
  id INT NOT NULL AUTO_INCREMENT,
  presensi_id INT DEFAULT NULL,
  user_id INT DEFAULT NULL,
  status_kehadiran ENUM('hadir','izin','sakit','alpha') DEFAULT 'hadir',
  waktu_absen TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (id),
  FOREIGN KEY (presensi_id) REFERENCES presensi (id),
  FOREIGN KEY (user_id) REFERENCES users (id)
);
```

Seed at least one `users` row with a `password_hash()` password and `role = 'admin'` to log in, plus `mata_pelajaran` rows if testing grade input.

## Getting Started

Requirements: PHP with the `mysqli` extension and MySQL (for example via Laragon or XAMPP).

```bash
git clone https://github.com/bgsAlan/SistemAkademik.git
cd SistemAkademik
php -S 127.0.0.1:8088
```

Update credentials in `config/db.php` if your MySQL host, user, password, or database name differ from `localhost`, `root`, empty password, and `sistem_akademik`.

Open `http://127.0.0.1:8088/view/login.php` in your browser (`index.php` is currently empty).

## Checks Run

Tested locally with PHP `8.3.31`, MySQL `8.0.30`, and headless Chrome:

- `php -l` passed with zero syntax errors across all 38 `.php` files.
- `GET /` returned HTTP `200` with `0` bytes (`index.php` is empty).
- Rendered 8 views without PHP warnings or console errors: `view/login.php`, `view/admin/dashboard_admin_view.php`, `view/admin/add_user_view.php`, `view/admin/open_presensi_view.php`, `view/guru/dashboard_guru_view.php`, `view/guru/data_nilai_view.php`, plus mobile (`390x844`) login and teacher dashboard views.
- Desktop (`1440px`) and mobile (`390px`) layouts had no horizontal overflow (`scrollWidth` matched `innerWidth`).
- Only failed network request during capture was HTTP `404` for `/favicon.ico`.

No automated test suite or live form-submission end-to-end test was run against production data.

## Known Limitations and Security Notes

These reflect the current repository state and are listed for transparency:

- Broken or missing navigation targets:
  - `index.php` is empty (0 bytes), so visiting `/` shows a blank page.
  - `layout/sidebar.php` links to `rekap_absensi_view.php`, which does not exist in `view/admin/`.
  - `view/guru/dashboard_guru_view.php` and `view/siswa/dashboard_siswa_view.php` both link `Lihat Nilai` to `list_nilai_view.php`, while the actual files are `view/guru/data_nilai_view.php` and `view/siswa/lihat_nilai.php`.
  - `layout/sidebar_siswa.php` desktop link for `Dashboard` points to `dashboard_guru_view.php` instead of `dashboard_siswa_view.php` (the mobile offcanvas link is correct).
- Minor markup and copy issues:
  - `view/siswa/dashboard_siswa_view.php` displays `"Lakukan presensi harian guru"` on the student attendance card.
  - `view/siswa/lihat_nilai.php` includes a student-name search form and a `Reset` link pointing to `data_nilai_view.php`, while `lihat_nilai_controller.php` only filters by the logged-in student.
  - `layout/header.php` closes `</body>` early (closed again in `layout/footer.php`), `view/admin/open_presensi_view.php` has three extra closing `</div>` tags, `view/guru/input_nilai_view.php` omits `layout/footer.php`, and `controller/get_nilai_controller.php` requires `config/db.php` twice.
- Schema mismatch on grade insert: `controller/insert_nilai_controller.php` inserts `(siswa_id, mapel_id, nilai)`, whereas `sistem_akademik.nilai` defines `guru_id` and `jenis_nilai` as `NOT NULL` with no defaults.
- Security hardening still needed before any real deployment:
  - Only `controller/proses_login.php` uses prepared statements; other controllers and views interpolate `$_POST`, `$_GET`, and `$_SESSION` values directly into `mysqli_query()` strings.
  - Dashboard views and action controllers do not enforce session login or `$_SESSION['role']` checks.
  - Several views echo database rows and session/query values without `htmlspecialchars()` (`view/login.php` already escapes `$error`).
  - `controller/presensi_end_controller.php` closes active attendance sessions via a `GET` link without CSRF protection.
- No `.sql` dump or `LICENSE` file is included in the repository.

## Author

Built by [bgsAlan](https://github.com/bgsAlan) (git commits under `Bagas Alan`).
