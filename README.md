# Bathala - Promotional Website

<div align="center">
  <h1>🃏 BATHALA 🃏</h1>
  <p><em>Mend the Shattered Balance</em></p>
  <p>A Filipino mythology-inspired roguelike where poker meets ancient spirits</p>
</div>

## 🌟 About the Game

**Bathala** is a single-player, deck-building roguelike set in a world steeped in Filipino mythology. The core of the game revolves around a unique **poker-based combat system** where you are the Babaylan, a spiritual leader tasked with restoring cosmic harmony in a corrupted realm.

## 🐳 Docker Lab Activity

### Group JAD

- Exequel Adizon
- Exequel Adizon
- Exequel Adizon
- Exequel Adizon
- Exequel Adizon

### Prerequisites
- **Docker** (v20 or higher)
- **Git** (for cloning the repository)

### Docker Lab Activity Instructions

This section provides detailed instructions for the Docker lab activity. Follow these steps to containerize the Bathala promotional website application.

#### Step 1: Understanding the Dockerfile
The project includes a pre-configured `Dockerfile` that:
- Uses a Node.js 18 Alpine base image for building
- Installs project dependencies
- Builds the React application
- Uses Nginx to serve the static files
- Exposes port 80 for web access

#### Step 2: Building the Docker Image

1. **Open your terminal/command prompt**
   Navigate to the project directory where the Dockerfile is located

2. **Build the Docker image**
   ```bash
   docker build -t bathala-website .
   ```
   This command will:
   - Create a Docker image named `bathala-website`
   - Use the current directory (.) as the build context
   - Execute the instructions in the Dockerfile
   - Create a multi-stage build (Node.js for build, Nginx for serving)

3. **Verify the image was created**
   ```bash
   docker images | grep bathala-website
   ```

#### Step 3: Running the Docker Container

1. **Run the Docker container**
   ```bash
   docker run -p 8080:80 bathala-website
   ```
   This command will:
   - Start a container from the `bathala-website` image
   - Map container port 80 to host port 8080
   - Serve the website via Nginx

2. **Open your browser**
   Navigate to `http://localhost:8080` to view the website

#### Step 4: Testing and Verification

1. **Run container in background (detached mode)**
   ```bash
   docker run -d -p 8080:80 --name bathala-container bathala-website
   ```

2. **Check running containers**
   ```bash
   docker ps
   ```

3. **View container logs**
   ```bash
   docker logs bathala-container
   ```

4. **Stop the container**
   ```bash
   docker stop bathala-container
   ```

5. **Remove the container**
   ```bash
   docker rm bathala-container
   ```

#### Step 5: Advanced Docker Commands

1. **Build with custom tag**
   ```bash
   docker build -t bathala-website:latest .
   ```

2. **Run with custom port**
   ```bash
   docker run -p 3000:80 bathala-website
   ```

3. **Run with environment variables**
   ```bash
   docker run -e NODE_ENV=production -p 8080:80 bathala-website
   ```

4. **Build with custom build arguments**
   ```bash
   docker build --build-arg NODE_ENV=production -t bathala-website .
   ```

#### Step 6: Docker Image Optimization Tips

- The Dockerfile uses multi-stage builds to keep the final image small
- Alpine Linux is used as the base image to reduce size
- Unnecessary build dependencies are not included in the final image
- Nginx serves static files efficiently

#### Step 7: Troubleshooting Common Issues

1. **Port already in use**
   - Change the host port: `docker run -p 8081:80 bathala-website`

2. **Permission errors**
   - Ensure Docker daemon is running with appropriate permissions

3. **Build context too large**
   - Check your `.dockerignore` file to exclude unnecessary files

4. **Container exits immediately**
   - Check the container logs with `docker logs <container_id>`

### Lab Exercise Tasks
Complete the following tasks as part of your Docker lab activity:

1. Build the Docker image and verify it exists
2. Run the container and access the website via browser
3. Stop and remove the container
4. Tag the image with a custom version
5. Explore container logs and system resources
6. Document any errors encountered and their solutions

### 🎮 Key Features

- **Strategic Poker-Based Combat**: Form powerful poker hands to attack, defend, and unleash special abilities
- **The Four Elemental Suits**: Apoy (Fire), Tubig (Water), Lupa (Earth), and Hangin (Air) with unique tactical advantages
- **Dynamic Difficulty Adjustment (DDA)**: Adaptive system that maintains player "flow" regardless of skill level
- **Procedural Content Generation (PCG)**: Infinite replayability with unique overworld maps for every run
- **The Landás System**: Choose between Conquest, Balance, or Mercy alignments that shape your narrative journey
- **Cultural Preservation**: Interactive mythology museum featuring authentic Filipino folklore and spirits

## 🚀 Quick Start

### Prerequisites
- **Node.js** (v16 or higher)
- **npm** or **yarn**

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/devlocke-acsad/bathala-game-website.git
   cd bathala-game-website
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npm run dev
   ```

4. **Open your browser**
   Navigate to `http://localhost:3000` to view the website

## 🛠️ Tech Stack

- **Frontend**: React 19.2.0 with TypeScript
- **Build Tool**: Vite 6.2.0
- **Styling**: Tailwind CSS with custom fonts
- **Fonts**:
  - **Dungeon Mode** (headings and UI)
  - **Pixeled English Font** (main branding)
  - **Satoshi** (body text)
- **Deployment**: Optimized for static hosting

## 📁 Project Structure

```
bathala-game-website/
├── components/          # React components
│   ├── ui/             # Reusable UI components
│   ├── Header.tsx      # Navigation header
│   ├── HeroSection.tsx # Main hero section
│   ├── GameSection.tsx  # Game features
│   ├── WorldSection.tsx # Game world lore
│   ├── ThesisSection.tsx # Research information
│   ├── FeaturesSection.tsx # Key features
│   ├── AboutSection.tsx # Team information
│   ├── MediaSection.tsx # Media content
│   └── Footer.tsx      # Footer with links
├── assets/             # Static assets
│   ├── fonts/          # Custom font files
│   └── images/         # Game images
├── App.tsx            # Main app component
├── index.html         # HTML template
└── package.json       # Dependencies and scripts
```

## 👥 Development Team

**University of Makati - Bachelor of Science in Computer Science Thesis Project**

- **Adizon, Exequel** - Project Lead, Game Designer, UI/UX Designer, Gameplay Developer
- **Cabus, Clement Harold Miguel** - DDA Developer, Gameplay Developer
- **Magtajas, Chester** - PCG Developer, Gameplay Developer, Sound Designer
- **Olimberio, David Christian** - Business Analyst, Gameplay Developer, UI/UX Designer
### 🤝 Special Thanks

We extend our gratitude to mythology experts **Mr. Nitten Nair (CEO of Mythlok)** and **Sir Alymer of Y Realm Studios** for their invaluable guidance in ensuring the respectful and authentic representation of Filipino culture.

## 🎯 Game Lore

In the beginning, the divine union of Bathala and Amihan created the islands—a paradise where elemental spirits lived in perfect balance. But this harmony was shattered when the *engkanto* (spirits of lies and illusion) corrupted the noble guardians of nature.

A prophecy foretells of a hero who can master the sacred elemental deck and mend the fractured world. That hero is you.

## 🌐 Links

- **Website**: [bathala.quest](https://bathala.quest)
- **Play Game**: [play.bathala.quest](https://play.bathala.quest)
- **GitHub**: [github.com/devlocke-acsad](https://github.com/devlocke-acsad)
- **Itch.io**: [devlockestudios.itch.io](https://devlockestudios.itch.io)

## 📄 Academic Context

This promotional website was developed as part of the research thesis "DEVELOPMENT OF BATHALA: A FILIPINO MYTHOLOGY-INSPIRED ROUGELIKE CARD GAME FEATURING RULE-BASED DYNAMIC DIFFICULTY ADJUSTMENT MODEL AND PROCEDURAL CONTENT GENERATION"

---

<div align="center">
  <p><strong>&copy; 2025 Devlocke Studios</strong></p>
  <p><em>Advancing game design through cultural preservation and adaptive systems research</em></p>
</div>
