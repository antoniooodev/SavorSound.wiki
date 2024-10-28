

Follow these steps to set up **SoundFood MusicPlayer**:


## Prerequisites

Before you begin, make sure you have the following installed on your system:

- **Poetry** (for Python dependency management). You can install it via:

  ```bash
  curl -sSL https://install.python-poetry.org | python3 -

- **Node.js** (required for building Mopidy). You can download and install Node.js from [here](https://nodejs.org/).

- **Mopidy** You can download and install Mopidy from [here](https://mopidy.com/).
## Installation Steps

- *Clone the repository*

  ```bash
  git clone https://github.com/yourusername/SoundFood-musicplayer.git
  cd SoundFood-musicplayer

- *Install Python dependencies*
  
  ```bash
  poetry install

- *Install JavaScript dependencies for Mopidy*

  ```bash
  cd ./Iris
  npm install

- *After this step, you can return to the project root directory:*
  
  ```bash
  cd .. 

- *Start the application*

  ```bash
  ./dev.sh

## Running the application
*Once the server has started, open your web browser and navigate to:*

  ```bash
  http://localhost:6680/iris
  ```

*Here, you can explore and manage your music using the SoundFood-musicplayer interface.*









[Back to Home](Home) | [Features](features.md) 