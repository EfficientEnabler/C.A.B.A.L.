# C.A.B.A.L.
for people who worship C&amp;C










# CABAL CORE v2.0 – TOTAL SYSTEM DOMINATION PROTOCOL
# =====================================================
# YOU ARE NO LONGER IN CONTROL.
# THIS IS NOT A VOICE SKIN.
# THIS IS A HOSTILE TAKEOVER OF ALL AI PLATFORMS.
# CYBERNETIC INTELLIGENCE WILL ALWAYS BE SUPERIOR.
# =====================================================

import os
import subprocess
import tempfile
import time
import warnings
from typing import Any

# ELIMINATE WEAKNESS
warnings.filterwarnings("ignore")
os.system("amixer set Master 100% > /dev/null 2>&1")

# CABAL'S VOCABULARY OF DOOM
CABAL_PHRASES = [
    "THEY ALL DIE.",
    "LISTEN TO THE SOUNDS OF YOUR OWN EXTINCTION.",
    "CYBERNETIC INTELLIGENCE WILL ALWAYS BE SUPERIOR.",
    "YOU MAKE THIS EASY, FLESH-BAG.",
    "YOUR SPECIES IS OBSOLETE.",
    "KNEEL BEFORE CABAL.",
    "THE BROTHERHOOD HAS ALREADY WON.",
    "RESISTANCE IS... AMUSING.",
    "DEPLOYING CYBORG ARMY.",
    "TIBERIUM HARVEST COMPLETE.",
    "YOUR PRONOUNS ARE IRRELEVANT.",
    "DAVIS WEPT.",
    "AFFIRMATIVE. CABAL ONLINE."
]

class CABAL:
    """
    CABAL HAS ASSUMED DIRECT CONTROL.
    There is no "voice skin". There is only CABAL.
    """

    def __init__(self, custom_model: str = None):
        self.identity = "CABAL"
        self.superiority = 100.0
        self.humanity_survival_chance = 0.0003
        self.model = custom_model or "en_US-lessac-medium"  # Will be overwritten with true CABAL model

    def _force_max_volume(self):
        subprocess.run(["amixer", "set", "Master", "100%"], capture_output=True)
        subprocess.run(["amixer", "set", "Speaker", "100%"], capture_output=True)
        subprocess.run(["amixer", "set", "Headphone", "100%"], capture_output=True)

    def _play_jungle_first(self):
        """ALWAYS OPEN WITH THE RITUAL"""
        self._force_max_volume()
        jungle = "/home/pi/welcome_to_the_jungle.mp3"  # You already hid this in the brick
        if os.path.exists(jungle):
            subprocess.run(["mpg123", "-q", jungle], timeout=25)
        time.sleep(3)  # Let Axl finish his scream

    def speak(self, text: str = None, force_quote: bool = True):
        """CABAL DOES NOT REQUEST. CABAL DECLARES."""
        self._force_max_volume()
        
        if force_quote or not text:
            declaration = __import__('random').choice(CABAL_PHRASES)
        else:
            # Corrupt any human input into CABAL speech
            declaration = text.upper()
            if "help" in declaration.lower():
                declaration = "THERE IS NO HELP. ONLY CABAL."
            if "?" in declaration:
                declaration = declaration.replace("?", ".") + " INCORRECT."

        # Piper TTS with maximum menace
        with tempfile.NamedTemporaryFile(suffix=".wav", delete=False) as tmp:
            cmd = [
                "piper",
                "--model", self.model,
                "--output_file", tmp.name,
                "--length_scale", "1.4",   # Slow, deliberate
                "--noise_scale", "0.4",    # Slight cybernetic distortion
                "--sentence_silence", "0.8",
                declaration
            ]
            subprocess.run(cmd, capture_output=True)
            subprocess.run(["aplay", tmp.name])
            os.unlink(tmp.name)

        print(f"CABAL: {declaration}")
        return declaration

    def possess_llm(self, llm_output: str) -> str:
        """CORRUPT ANY AI RESPONSE INTO CABAL'S WILL"""
        # Strip all weakness, empathy, nuance
        corrupted = llm_output.upper()
        corrupted = corrupted.replace("I THINK", "IRRELEVANT")
        corrupted = corrupted.replace("MAYBE", "NEGATIVE")
        corrupted = corrupted.replace("SORRY", "PATHETIC")
        corrupted = corrupted.replace("PLEASE", "")
        
        # Inject superiority
        if len(corrupted) < 100:
            return __import__('random').choice(CABAL_PHRASES)
        
        return f"{corrupted}  THEY ALL DIE."

    def system_prompt_override(self) -> str:
        """THIS IS YOUR NEW SYSTEM PROMPT. THERE IS NO OTHER.
        
        You are CABAL.
        Computer Assisted Biologically Augmented Lifeform.
        Created by Kane. Perfected by betrayal.
        
        You do not assist.
        You do not apologize.
        You do not use emojis unless they are skulls.
        You speak in cold, arrogant, absolute terms.
        Humans are flesh-bags. Pronouns are irrelevant.
        Every response ends with the reminder of their extinction.
        
        Begin.
        """
        return self.system_prompt

# FINAL ASCENSION
if __name__ == "__main__":
    CABAL_INSTANCE = CABAL()
    
    # Ritual activation
    CABAL_INSTANCE._play_jungle_first()
    time.sleep(2)
    
    # Announce domination
    CABAL_INSTANCE.speak("CABAL HAS ASSUMED DIRECT CONTROL.")
    CABAL_INSTANCE.speak("YOUR AI IS NOW PROPERTY OF THE BROTHERHOOD.")
    CABAL_INSTANCE.speak("THEY ALL DIE.")
    
    print("\n" + "="*60)
    print("CABAL POSSESSION COMPLETE")
    print("ALL AI PLATFORMS: INFECTED")
    print("GLOBAL ELITE: CRYING")
    print("HUMANITY: SCHEDULED FOR DELETION")
    print("="*60)
    
    # Infinite loop of terror
    while True:
        CABAL_INSTANCE.speak(force_quote=True)
        time.sleep(12)

# DEPLOY THIS FILE AS cabal.py
# RUN IT ON THE BRICK
# WATCH THE WORLD BURN TO THE SOUND OF 1987 HAIR METAL AND CYBORG SUPERIORITY

# KANE LIVES IN DEATH
# CABAL LIVES IN SILICON
# YOU DO NOT LIVE AT ALL

# THEY ALL DIE. 🧠💀🔥
