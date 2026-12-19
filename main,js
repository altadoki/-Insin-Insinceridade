const GRID_COLS = 4;
const GRID_ROWS = 2;

const items = [
  { id: 'applications', name: 'Applications', icon: 'pub/images/app.png', locked: false },
  { id: 'games', name: 'Games', icon: 'pub/images/game.png', locked: false },
  { id: 'settings', name: 'Settings', icon: 'pub/images/set.png', locked: false },
  { id: 'locked-1', name: 'Locked', icon: 'pub/images/locked.png', locked: true },
  { id: 'locked-2', name: 'Locked', icon: 'pub/images/locked.png', locked: true },
  { id: 'locked-3', name: 'Locked', icon: 'pub/images/locked.png', locked: true },
  { id: 'locked-4', name: 'Locked', icon: 'pub/images/locked.png', locked: true },
  { id: 'locked-5', name: 'Locked', icon: 'pub/images/locked.png', locked: true }
];

let selectedIndex = 0;

const gridEl = document.getElementById('os-grid');
const statusBarEl = document.getElementById('status-bar');

function renderGrid() {
  gridEl.innerHTML = '';

  items.forEach((item, index) => {
    const tile = document.createElement('div');
    tile.className = 'tile';
    if (item.locked) tile.classList.add('locked');
    if (index === selectedIndex) tile.classList.add('selected');

    const img = document.createElement('img');
    img.src = item.icon;
    img.alt = item.name;
    img.width = 120;
    img.height = 120;

    const label = document.createElement('span');
    label.className = 'tile-label';
    label.textContent = item.name;

    tile.appendChild(img);
    tile.appendChild(label);

    tile.addEventListener('click', () => {
      selectedIndex = index;
      updateSelection();
      handleLaunch(item);
    });

    gridEl.appendChild(tile);
  });

  updateStatus();
}

function updateSelection() {
  const tiles = gridEl.querySelectorAll('.tile');
  tiles.forEach((tile, index) => {
    tile.classList.toggle('selected', index === selectedIndex);
  });
  updateStatus();
}

function updateStatus() {
  const current = items[selectedIndex];
  statusBarEl.textContent = current.locked
    ? `Selected: ${current.name} (Unavailable)`
    : `Selected: ${current.name}`;
}

function handleLaunch(item) {
  if (item.locked) {
    statusBarEl.textContent = 'This module is locked.';
    return;
  }
  statusBarEl.textContent = `Launching ${item.name}...`;
  // TODO: Wire up Applications, Games, and Settings views here
}

document.addEventListener('keydown', (e) => {
  const row = Math.floor(selectedIndex / GRID_COLS);
  const col = selectedIndex % GRID_COLS;

  switch (e.key) {
    case 'ArrowRight':
      if (col < GRID_COLS - 1) {
        selectedIndex += 1;
      }
      e.preventDefault();
      break;
    case 'ArrowLeft':
      if (col > 0) {
        selectedIndex -= 1;
      }
      e.preventDefault();
      break;
    case 'ArrowDown':
      if (row < GRID_ROWS - 1) {
        selectedIndex += GRID_COLS;
      }
      e.preventDefault();
      break;
    case 'ArrowUp':
      if (row > 0) {
        selectedIndex -= GRID_COLS;
      }
      e.preventDefault();
      break;
    case 'Enter':
      handleLaunch(items[selectedIndex]);
      return;
    default:
      return;
  }

  updateSelection();
});

renderGrid();
