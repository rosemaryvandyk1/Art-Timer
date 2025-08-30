import streamlit as st
from datetime import datetime, timedelta
import time

st.set_page_config(page_title="Class Timer", page_icon="⏰", layout="centered")

st.title("⏰ Class Timer")

# Input fields
focus_time = st.number_input("Focus Time (minutes):", min_value=1, value=5)
work_time = st.number_input("Work Time (minutes):", min_value=1, value=15)
cleanup_time = st.number_input("Cleanup Time (minutes):", min_value=1, value=5)
class_end_time = st.text_input("Class End Time (HH:MM AM/PM):", "12:00 PM")

# Start button
if st.button("Start Timer"):
    try:
        class_end = datetime.strptime(class_end_time, "%I:%M %p")
        total_duration = timedelta(minutes=focus_time + work_time + cleanup_time)
        start_time = class_end - total_duration
        st.success(f"Class Start Time: {start_time.strftime('%I:%M %p')}")

        # Sections
        sections = [
            ("Focus", focus_time),
            ("Work", work_time),
            ("Cleanup", cleanup_time)
        ]

        for section_name, minutes in sections:
            st.write(f"### {section_name} Time")
            progress = st.progress(0)
            for i in range(minutes):
                time_left = minutes - i
                st.write(f"⏳ {time_left} minutes left in {section_name}")
                progress.progress((i + 1) / minutes)
                time.sleep(60)  # wait one minute
            st.success(f"✅ {section_name} finished!")

    except ValueError:
        st.error("Please enter the class end time in the format HH:MM AM/PM (e.g., 2:30 PM)")
