Creating a main class:

Every main class must extend EnchantmentAddon.

You have access to onEnable and onDisable, just like a normal Bukkit plugin.

You do not have access to the main class, and should NOT use Bukkit to gain access to it.

Each EnchantmentAddon requires an addon.yml file. It will be treated like a plugin.yml, and requires:
- Name
- Author
- Version

Fields can be annotated with [[ConfigurationField|Configuration]] and [[EnchantmentListener|EnchantmentListener]].

# Standalone plugins

Enchantments can be registered using StandaloneEnchantHandler.

Ex:
`StandaloneEnchantHandler.getInstance().createEnchantment(myPlugin, MyEnchantment.class);`