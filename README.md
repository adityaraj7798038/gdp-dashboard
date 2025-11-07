# :earth_americas: GDP dashboard template

A simple Streamlit app showing the GDP of different countries in the world.

[![Open in Streamlit](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://gdp-dashboard-template.streamlit.app/)

### How to run it on your own machine

1. Install the requirements

   ```
   $ pip install -r requirements.txt
   ```

2. Run the app

   ```
   $ streamlit run streamlit_app.py
   ```
import streamlit as st
from joker_generator import generate_joker, render_avatar
from PIL import Image

st.set_page_config(page_title="Joker Generator", layout="centered")

st.title("🎭 Game Joker Character Generator")

num = st.slider("How many Jokers?", 1, 20, 5)

if st.button("Generate"):
    st.subheader(f"Generating {num} Joker Characters...")
    for i in range(1, num+1):
        c = generate_joker(i)
        st.markdown(f"### {c['name']}")
        st.write(c["backstory"])
        avatar_path = render_avatar(c)
        img = Image.open(avatar_path)
        st.image(img, width=200)
