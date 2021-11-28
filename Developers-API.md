Welcome to the EasyPluginCore wiki!

`EasyPluginCore.getAPIVersion()` returns a string of current API verison.

# GUI
`0.1+`
You can create GUITables with Slots and SlotRunnables

`0.4+`
Added "closable" flag, witch don't allow to close GUITable by pressing escape button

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
            GUITable guiTable = new GUITable("Test GUITable", 5, matrix, false);
            guiTable.open(sender);
        }
        catch (Exception e)
        {
            e.printStackTrace();
        }

# JSON
`0.1+`
EPC has compiled-in JSON library. There is no need to import it via external libraries. (org.json)

# Items
`0.1+`
`Items.createNamedItem(final ItemStack item, final String name, final String... lore)` returns named ItemStack with lore

# Config
`0.1+`
`ConfigFile` object helps to get prefixed and colored strings and much more.


# Data
`0.1+`
`DataManager` helps load string from file and save any string to different pathes


