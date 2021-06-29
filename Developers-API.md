Welcome to the EasyPluginCore wiki!

# GUI

You can create GUITables with Slots and SlotRunnables

Example: 

        HashMap<Integer, Slot> matrix = new HashMap<>();
        ItemStack itemStack = new ItemStack(Material.ACACIA_DOOR, 1);
        SlotRunnable slotRunnable = new SlotRunnable() {
            @Override
            public void run() {
                System.out.println("Clicked on first Slot!");
            }
        };

        Slot slot = new Slot(slotRunnable, itemStack);

        ItemStack itemStack2 = new ItemStack(Material.PAPER, 1);
        


        SlotRunnable slotRunnable2 = new SlotRunnable() {
            @Override
            public void run() {
                System.out.println("Clicked on second Slot!");
            }
        };

        Slot slot2 = new Slot(slotRunnable2, itemStack2);

        matrix.put(3, slot);
        matrix.put(15, slot2);

        try {
            GUITable guiTable = new GUITable("Test GUITable", 5, matrix);
            guiTable.open(sender);
        }
        catch (Exception e)
        {
            e.printStackTrace();
        }

# JSON

EPC has compiled-in JSON library. There is no need to import it via external libraries. (org.json)

# Items

`Items.createNamedItem(final ItemStack item, final String name, final String... lore)` returns named ItemStack with lore

# Config

`ConfigFile` object helps to get prefixed and colored strings and much more.


# Data

`DataManager` helps load string from file and save any string to different pathes


