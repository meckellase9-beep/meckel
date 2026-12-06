import pandas as pd
import streamlit as st

st.set_page_config(
    page_title="Kalkulator IPS & IPK Mahasiswa",
    page_icon="🎓",
    layout="centered",
)

BOBOT_NILAI = {
    "A": 4.00,
    "A-": 3.75,
    "B+": 3.50,
    "B": 3.00,
    "B-": 2.75,
    "C+": 2.50,
    "C": 2.00,
    "D": 1.00,
    "E": 0.00,
}


def batas_sks_berikutnya(ips: float) -> int:
    if ips >= 3.00:
        return 24
    if ips >= 2.50:
        return 21
    if ips >= 2.00:
        return 18
    if ips >= 1.50:
        return 15
    return 12


def predikat_kelulusan(ipk: float) -> str:
    if ipk >= 3.51:
        return "Dengan Pujian (Cumlaude)"
    if ipk >= 3.01:
        return "Sangat Memuaskan"
    if ipk >= 2.76:
        return "Memuaskan"
    if ipk >= 2.00:
        return "Cukup"
    return "Perlu Perbaikan / Evaluasi"


def hitung_ips_dari_df(df: pd.DataFrame) -> tuple[int, float, float, pd.DataFrame]:
    hasil = df.copy()
    hasil["SKS"] = pd.to_numeric(hasil["SKS"], errors="coerce").fillna(0).astype(int)
    hasil["Bobot"] = hasil["Nilai Huruf"].map(BOBOT_NILAI).fillna(0.0)
    hasil["Poin Mutu"] = hasil["SKS"] * hasil["Bobot"]

    total_sks = int(hasil["SKS"].sum())
    total_poin = float(hasil["Poin Mutu"].sum())
    ips = total_poin / total_sks if total_sks > 0 else 0.0
    return total_sks, total_poin, ips, hasil


def hitung_ipk_gabungan(
    sks_lalu: int, ipk_lalu: float, sks_baru: int, poin_baru: float
) -> tuple[int, float]:
    total_sks = sks_lalu + sks_baru
    if total_sks == 0:
        return 0, 0.0
    total_poin_kum = (ipk_lalu * sks_lalu) + poin_baru
    return total_sks, total_poin_kum / total_sks


st.title("🎓 Kalkulator IPS & IPK Mahasiswa")
st.write(
    "Hitung **Indeks Prestasi Semester (IPS)** dan **Indeks Prestasi Kumulatif (IPK)** "
    "secara interaktif, lengkap dengan estimasi batas SKS semester berikutnya."
)

with st.expander("Lihat Tabel Bobot Nilai Huruf"):
    bobot_df = pd.DataFrame(
        [{"Nilai Huruf": k, "Bobot": f"{v:.2f}"} for k, v in BOBOT_NILAI.items()]
    )
    st.dataframe(bobot_df, use_container_width=True, hide_index=True)

mode = st.radio(
    "Pilih Mode Perhitungan:",
    [
        "Hitung IPS Semester Ini",
        "Hitung IPS + IPK Gabungan (dengan SKS & IPK Sebelumnya)",
    ],
)

st.divider()

if mode == "Hitung IPS + IPK Gabungan (dengan SKS & IPK Sebelumnya)":
    st.subheader("Data Akademik Sebelumnya")
    col_prev1, col_prev2 = st.columns(2)
    with col_prev1:
        sks_lalu = st.number_input(
            "Total SKS Sebelumnya", min_value=0, max_value=200, value=0, step=1
        )
    with col_prev2:
        ipk_lalu = st.number_input(
            "IPK Sebelumnya (0.00 - 4.00)",
            min_value=0.00,
            max_value=4.00,
            value=0.00,
            step=0.01,
            format="%.2f",
        )

st.subheader("Daftar Mata Kuliah Semester Ini")
st.caption("Kamu bisa menambah atau menghapus baris langsung pada tabel di bawah ini.")

default_mk = pd.DataFrame(
    [
        {"Mata Kuliah": "Mata Kuliah 1", "SKS": 3, "Nilai Huruf": "A"},
        {"Mata Kuliah": "Mata Kuliah 2", "SKS": 3, "Nilai Huruf": "B+"},
        {"Mata Kuliah": "Mata Kuliah 3", "SKS": 2, "Nilai Huruf": "A-"},
    ]
)

edited_df = st.data_editor(
    default_mk,
    num_rows="dynamic",
    use_container_width=True,
    column_config={
        "Mata Kuliah": st.column_config.TextColumn("Mata Kuliah", required=True),
        "SKS": st.column_config.NumberColumn(
            "SKS", min_value=1, max_value=12, step=1, required=True
        ),
        "Nilai Huruf": st.column_config.SelectboxColumn(
            "Nilai Huruf",
            options=list(BOBOT_NILAI.keys()),
            required=True,
        ),
    },
)

if st.button("Hitung IPS & IPK", type="primary"):
    total_sks, total_poin, ips, rincian_df = hitung_ips_dari_df(edited_df)

    if total_sks == 0:
        st.warning("Masukkan minimal satu mata kuliah dengan jumlah SKS lebih dari 0.")
    else:
        st.subheader("Hasil Perhitungan")
        col1, col2, col3 = st.columns(3)
        col1.metric("Total SKS Semester", f"{total_sks} SKS")
        col2.metric("IPS Semester Ini", f"{ips:.2f}")
        col3.metric("Est. Maks SKS Next", f"{batas_sks_berikutnya(ips)} SKS")

        if mode == "Hitung IPS + IPK Gabungan (dengan SKS & IPK Sebelumnya)":
            total_sks_kum, ipk_baru = hitung_ipk_gabungan(
                int(sks_lalu), float(ipk_lalu), total_sks, total_poin
            )
            st.markdown("#### Rekapitulasi Kumulatif (IPK)")
            k_col1, k_col2 = st.columns(2)
            k_col1.metric("Total SKS Kumulatif", f"{total_sks_kum} SKS")
            k_col2.metric("IPK Terbaru", f"{ipk_baru:.2f}")
            st.info(f"**Predikat Sementara:** {predikat_kelulusan(ipk_baru)}")

        st.markdown("#### Rincian Poin Mutu per Mata Kuliah")
        tampil_df = rincian_df.copy()
        tampil_df["Bobot"] = tampil_df["Bobot"].map(lambda x: f"{x:.2f}")
        tampil_df["Poin Mutu"] = tampil_df["Poin Mutu"].map(lambda x: f"{x:.2f}")
        st.dataframe(tampil_df, use_container_width=True, hide_index=True)
