

Follow these steps to set up **SoundFood MusicPlayer**:


## Prerequisites

Before you begin, make sure you have the following installed on your system:

- **Poetry** (for Python dependency management). You can install it via:

  ```bash
  curl -sSL https://install.python-poetry.org | python3 -

- **Node.js** (required for building Mopidy). You can download and install Node.js from [here](https://nodejs.org/).

- **Mopidy** You can download and install Mopidy from [here](https://mopidy.com/).
## Installation Steps

### To install using Poetry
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

### To install manually

- *Clone the repository*

  ```bash
  git clone https://github.com/yourusername/SoundFood-musicplayer.git
  cd SoundFood-musicplayer

- *Install package*
  
  ```bash
  cd Iris
  sudo python3 setup.py install

- *Run*

  ```bash
  sudo sh -c 'echo "mopidy  ALL=NOPASSWD:   XXX/mopidy_iris/system.sh" >> /etc/sudoers'
  ```
  to allow mopidy user sudo permission to run the Iris installer, where XXX is your path to Iris



## Running the application

1. Start the Mopidy server: `service mopidy start` (or `mopidy` if you are not [running Mopidy as a service](https://docs.mopidy.com/en/latest/running/#running-as-a-service)).

2. Open your browser at [http://localhost:6680/iris/](http://localhost:6680/iris/) (or `http://hostname:6680/iris/`, where `hostname` is your server's hostname or IP address).

*Tip*: you can build a shareable link to pre-populate the Initial Setup step by appending your host and port values to the URL.  
For example: [https://my-iris-proxy/iris/initial-setup?host=my-other-iris-proxy&port=1234](https://my-iris-proxy/iris/initial-setup?host=my-other-iris-proxy&port=1234)

*Here, you can explore and manage your music using the SoundFood-musicplayer interface.*









[Back to Home](Home) | [Features](features.md) 