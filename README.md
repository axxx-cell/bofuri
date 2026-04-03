
class BOFURIGame:
    def __init__(self, player_name):
        self.name = player_name
        self.level = 1
        self.stat_points = 50 # Starting points to allocate
        
        # Base stats
        self.stats = {
            "defense": 0,
            "attack": 0,
            "speed": 0,
            "luck": 0,
            "magic": 0,
            "vitality": 0,
            "intelligence": 0,
            "charm": 0
        }
        
        self.skills = []
        self.passive_bonus = ""

    # Allocate stats freely - NO RESTRICTIONS!
    def allocate_stats(self, stat, amount):
        if amount > self.stat_points:
            print("Not enough stat points!")
            return
        self.stats[stat] += amount
        self.stat_points -= amount
        self.update_build_effects() # Update skills/bonuses after allocating

    # Check build and give OP effects/skills
    def update_build_effects(self):
        total_stats = sum(self.stats.values())
        self.skills.clear()
        self.passive_bonus = ""

        # Get highest stat
        highest_stat = max(self.stats, key=self.stats.get)
        highest_value = self.stats[highest_stat]

        # If 80%+ points in one stat = SPECIAL OP BUILD
        if highest_value / total_stats >= 0.8:
            if highest_stat == "defense":
                self.passive_bonus = "Damage taken reduced by 99% | Reflect 200% damage"
                self.skills = ["Absolute Defense", "Devour Attack", "Trap Immunity"]
            
            elif highest_stat == "attack":
                self.passive_bonus = "Damage x5 | Ignore all defense"
                self.skills = ["Mega Crush", "AOE Smash", "Destroy Terrain"]
            
            elif highest_stat == "speed":
                self.passive_bonus = "95% dodge chance | Attack 10x faster"
                self.skills = ["Shadow Step", "Multi Hit", "Afterimage"]
            
            elif highest_stat == "luck":
                self.passive_bonus = "100% Crit Rate | Always find rare loot"
                self.skills = ["Divine Blessing", "Loot God", "Bad Luck Immunity"]
            
            elif highest_stat == "magic":
                self.passive_bonus = "MP cost -90% | Spell power x4"
                self.skills = ["Ultimate Magic", "Party Heal All", "Familiar Summon"]
            
            elif highest_stat == "vitality":
                self.passive_bonus = "HP x10 | Regen 50% HP per second"
                self.skills = ["Last Stand", "Hyper Growth", "Survive at 0 HP"]
            
            elif highest_stat == "intelligence":
                self.passive_bonus = "Craft quality +200% | Trap damage x10"
                self.skills = ["Godly Crafting", "Modify Equipment", "Base Defense"]
            
            elif highest_stat == "charm":
                self.passive_bonus = "Party stats +100% | Tame any monster"
                self.skills = ["Monster Friend", "Leadership Aura", "Negotiation"]

    # Show player status
    def show_status(self):
        print(f"\n===== PLAYER STATUS: {self.name} =====")
        print(f"Level: {self.level} | Remaining Points: {self.stat_points}")
        print("\nSTATS:")
        for stat, value in self.stats.items():
            print(f"{stat.title()}: {value}")
        print(f"\n✨ PASSIVE: {self.passive_bonus}")
        print(f"⚔️ SKILLS: {', '.join(self.skills)}")
        print("="*40)


# ------------------------------
# EXAMPLE USAGE - TEST DIFFERENT BUILDS
# ------------------------------
if __name__ == "__main__":
    # Make Maple (Full Defense build)
    maple = BOFURIGame("Maple")
    maple.allocate_stats("defense", 50)
    maple.show_status()

    # Make Sally (Full Speed build)
    sally = BOFURIGame("Sally")
    sally.allocate_stats("speed", 50)
    sally.show_status()

    # Make Mai & Yui (Full Attack build)
    mai = BOFURIGame("Mai")
    mai.allocate_stats("attack", 50)
    mai.show_status()
