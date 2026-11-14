# Developer API

This is the technical documentation for the Developer API, Here we will explain the following:

- [Getting Started](#getting-started)
- [Custom Augments](#custom-augments)
- [Custom Totem Upgrades](#custom-totem-upgrades)
- [Custom Currency](#custom-currency)
- [Custom Conditions](#custom-conditions)

It is recommended that you have a good understanding of Java and Paper API, alongside adding Folia compatible features before attempting to create custom content, you may join our [Discord](https://discord.com/invite/B9uCCVF) for help.

# Getting Started

The most important first step is to import the API into your project, it is recommended to use [Gradle](https://gradle.org/) or [Maven](https://maven.apache.org/) to manage your dependencies.

Replace `${version}` with the latest version of the API, you can find the latest version on the [releases page](https://github.com/Oribuin/Fishing/releases)

### Gradle (build.gradle.kts)

```kts
repositories {
    // Other repositories... 
    maven("https://repo.rosewooddev.io/repository/public/")
}

dependencies {
    // Other dependencies... 
    compileOnly("dev.oribuin:fishing:${version}")
}
```

### Maven (pom.xml)

```xml

<repositories>
    <!-- Other repositories... -->
    <repository>
        <id>rosewooddev</id>
        <url>https://repo.rosewooddev.io/repository/public/</url>
    </repository>
</repositories>

<dependencies>
<!-- Other dependencies... -->
<dependency>
    <groupId>dev.oribuin</groupId>
    <artifactId>fishing</artifactId>
    <version>${version}</version>
    <scope>provided</scope>
</dependency>
</dependencies>
```

In your **plugin.yml** file, you must add the following line to your plugin's dependencies:

```yaml
softdepend: [ Fishing ]
```

# Custom Augments

Augments are custom enchantments that can be applied to fishing rods, they can be created by extending the `Augment` class and implementing the required methods.

Existing implementations of augments can be found [here](https://github.com/Oribuin/Fishing/tree/main/src/main/java/dev/oribuin/fishing/model/augment/impl).

In this example, we will create a custom augment that restores health when the player catches a fish.

```java
import dev.oribuin.fishing.api.event.impl.FishCatchEvent;
import dev.oribuin.fishing.config.TextMessage;
import dev.oribuin.fishing.model.augment.Augment;
import dev.oribuin.fishing.util.FishUtils;
import dev.oribuin.fishing.util.Placeholders;
import org.bukkit.attribute.Attribute;
import org.bukkit.attribute.AttributeInstance;
import org.spongepowered.configurate.objectmapping.ConfigSerializable;

@ConfigSerializable
public class AugmentExample extends Augment {

    private String formula = "<level> * 0.5";
    private TextMessage message = new TextMessage("<#93bc80><b>Fishing <gray>| <white>You have restored <#93bc80><health> <white>health!")

    /**
     * Create a new type of augment with a name and description.
     * <p>
     * Augment names must be unique and should be in snake_case, this will be used to identify the augment in the plugin, once implemented it should not be changed.
     */
    public AugmentExample() {
        super("api-example", "<gray>Restores health when you catch a fish.");
        this.setMaxLevel(67);
        this.registerListener(FishCatchEvent.class, this::onFishCatch);
    }

    /**
     * The method that will be called when the player catches a fish.
     *
     * @param event The event that was called when the fish was caught
     * @param level The level of the ability that was used, if applicable (0 if not)
     */
    @Override
    public void onFishCatch(FishCatchEvent event) {
        AttributeInstance health = event.getPlayer().getAttribute(Attribute.MAX_HEALTH);
        if (health == null) return;

        if (event.getPlayer().getHealth() >= health.getValue()) return;

        double toRestore = FishUtils.evaluate(Placeholders.of("level", this.level).applyString(this.formula)); // <level> * 0.5
        event.getPlayer().setHealth(Math.min(health.getValue(), event.getPlayer().getHealth() + toRestore));
        message.send(event.getPlayer(), "health", toRestore);
    }

}
```

### Registering the Augment

To register the augment, In your main class, You must register the augment using the `AugmentRegistry#register(Supplier<Augment>)` method.
Here is an example of how to register the augment:

```java
import dev.oribuin.fishing.manager.AugmentManager;
import org.bukkit.Bukkit;
import org.bukkit.plugin.java.JavaPlugin;

public class MyPlugin extends JavaPlugin {

    @Override
    public void onEnable() {
        // Check if the Fishing plugin is enabled, not neccessary if the fishing plugin is a hard-dependency.
        if (Bukkit.getPluginManager().isPluginEnabled("Fishing")) {
            AugmentManager.register("example", AugmentExample.class);
        }
    }
}
```

### Registering Augment Events

Found that the event you want to listen to is not being called? You must listen to the event yourself call the `FishEventshandler#callEvents(Map<T extends FishEventsHandler, Integer>, Event)` method.

Here is an example of how to use this method:

```java
import com.destroystokyo.paper.event.player.PlayerJumpEvent;
import dev.oribuin.fishing.FishingPlugin;
import dev.oribuin.fishing.model.augment.Augment;
import org.bukkit.event.EventHandler;
import org.bukkit.event.EventPriority;
import org.bukkit.event.Listener;
import org.bukkit.inventory.ItemStack;
import org.jetbrains.annotations.NotNull;

import java.util.Map;

public class PluginListeners implements Listener {

    /**
     * Call all the player's augments when they jump
     *
     * @param event The player jump event
     */
    @EventHandler(priority = EventPriority.NORMAL, ignoreCancelled = true)
    public void onJump(@NotNull PlayerJumpEvent event) {
        FishingPlugin plugin = FishingPlugin.get();
        ItemStack rod = event.getPlayer().getInventory().getItemInMainHand();
        Map<String, Augment> augments = plugin.getAugmentManager().getAugments(rod);
        augments.values().forEach(augment -> augment.handleEvent(event));
    }

}
```

# Custom Totem Upgrades

Totem Upgrades are bought and applied to a player's totem, they can be created by extending the `TotemUpgrade` class. All upgrades class names should begin with `TUpgrade` to differentiate between player skill upgrades. (TotemUpgradeName would be simply too long...)

You can find examples of existing implementations [here](Ihttps://github.com/Oribuin/Fishing/tree/main/src/main/java/dev/oribuin/fishing/model/totem/upgrade/impl).

```java
import com.destroystokyo.paper.ParticleBuilder;
import dev.oribuin.fishing.FishingPlugin;
import dev.oribuin.fishing.api.event.impl.InitialFishCatchEvent;
import dev.oribuin.fishing.model.totem.Totem;
import dev.oribuin.fishing.model.totem.upgrade.Toggleable;
import dev.oribuin.fishing.model.totem.upgrade.TotemTickable;
import dev.oribuin.fishing.model.totem.upgrade.TotemUpgrade;
import org.bukkit.Location;
import org.bukkit.Material;
import org.bukkit.Particle;
import org.bukkit.entity.Player;
import org.bukkit.inventory.ItemStack;
import org.jetbrains.annotations.NotNull;
import org.spongepowered.configurate.objectmapping.ConfigSerializable;

import java.util.List;
import java.util.function.Supplier;

/**
 * Creates a new totem upgrade within the plugin. TotemTickable is an optional interface that will add a task to the upgrade, Totem Upgrades can only have an impact while the totem is activated, anything else would probably be performance intensive and probably wouldn't be very balanced.
 * <p>
 * To be honest, all totem upgrades should probably be toggleable to stop it from being MISERABLE for the player, but its fine to not do that too...
 */
@ConfigSerializable
public class TUpgradeExample extends TotemUpgrade implements TotemTickable, Toggleable {

    private transient boolean activated; // transient = not added in the config

    /**
     * Creates a new totem upgrades with the name "example"
     */
    public TUpgradeExample() {
        super();
        this.activated = false;
        this.description = List.of("<gray>Gives the player a diamond when they catch a custom fish");
        this.upgradeIcon.setMaterial(Material.DIAMOND); // Try to make icons make sense & are unique
        this.upgradeIcon.setLore(this.description, this.upgradeIcon.getLore()); // lore :) description maybe go in constructor actually... 
        this.registerListener(InitialFishCatchEvent.class, this::onInitialCatch);

    }

    /**
     * Get the identifier for the totem upgrade
     *
     * @return The upgrade supplier
     */
    @Override
    public Supplier<String> getIdentifier() {
        return () -> "example";
    }

    /**
     * The functionality provided when a player is first starting to catch a fish, Use this to determine how many fish should be generated.
     *
     * @param event The event that was called when the fish was caught
     */
    @Override
    public void onInitialCatch(InitialFishCatchEvent event) {
        Player player = event.getPlayer();
        ItemStack diamond = new ItemStack(Material.DIAMOND);
        player.getScheduler().run(FishingPlugin.get(),
                _ -> player.getInventory().addItem(diamond),
                null
        );
    }


    /**
     * The functionality to run async while the totem is active
     *
     * @param totem The totem that is active
     */
    @Override
    public void tick(@NotNull Totem totem) {
        Location position = totem.getPosition();
        double radius = totem.getRadius();

        // spawn blue particles around the totem
        ParticleBuilder builder = new ParticleBuilder(Particle.FALLING_DUST);
        builder.speed(0);
        builder.location(position);
        builder.offset(radius, radius, radius);
        builder.data(Material.LIGHT_BLUE_CONCRETE_POWDER.createBlockData());
        builder.count(5);
        builder.spawn();
    }


    /**
     * Whether the task should be run asynchronously, If the server is running folia this is ignored
     *
     * @return Whether the task needs to be run synchronously
     */
    @Override
    public boolean isAsync() {
        return true; // effects = async, modifying entities/world not async :)
    }

    /**
     * Check whether a totem upgrade has been toggled on
     *
     * @return Whether the totem upgrade is activated
     */
    @Override
    public boolean isActivated() {
        return this.activated;
    }

    /**
     * Set a totem upgrade to activated or not
     *
     * @param activated Whether the totem upgrade is activated
     */
    @Override
    public void setActivated(boolean activated) {
        this.activated = activated;
    }

}
```

### Registering the Upgrade

To register the totem upgrade, In your main class, You must register the currency using the `TotemUpgradeRegistry#register(String, Class<TotemUpgrade>)` method.

Here is an example of how to register the upgrade:

```java
import dev.oribuin.fishing.model.totem.upgrade.TotemUpgradeRegistry;
import org.bukkit.Bukkit;
import org.bukkit.plugin.java.JavaPlugin;

public class MyPlugin extends JavaPlugin {

    @Override
    public void onEnable() {
        // Check if the Fishing plugin is enabled, not neccessary if the fishing plugin is a hard-dependency.
        if (Bukkit.getPluginManager().isPluginEnabled("Fishing")) {
            TotemUpgradeRegistry.register("example", TUpgradeExample.class);
        }
    }
}
```

# Custom Currency

Have a custom currency you want to use for the plugin? You can create a custom currency by implementing the `Currency<T>` interface.

The <T> type is the type of the currency, this can be a `Double`, `Integer`, `Long`, or any other type that you want to use.

Existing implementations of currencies can be found [here](https://github.com/Oribuin/Fishing/tree/main/src/main/java/dev/oribuin/fishing/model/condition/impl).

In this example, we will create a custom currency that uses `Double` as the type.

```java
import dev.oribuin.fishing.model.economy.Currency;
import org.bukkit.OfflinePlayer;
import org.jetbrains.annotations.NotNull;

import java.util.UUID;

public class BankCurrency implements Currency<Double> {

    @Override
    public String name() {
        return "bank_balance";
    }

    @Override
    public @NotNull Number amount(@NotNull OfflinePlayer player, @NotNull Double content) {
        return new BankAccount(player.getUniqueId()).getBalance();
    }

    @Override
    public boolean has(@NotNull OfflinePlayer player, @NotNull Double content) {
        return this.amount(player, content).doubleValue() >= content;
    }

    @Override
    public void give(@NotNull OfflinePlayer player, @NotNull Double content) {
        BankAccount account = new BankAccount(player.getUniqueId());
        account.setBalance(account.getBalance() + content);
    }

    @Override
    public void take(@NotNull OfflinePlayer player, @NotNull Double content) {
        BankAccount account = new BankAccount(player.getUniqueId());
        account.setBalance(account.getBalance() - content);
    }

    /**
     * Example class to represent a bank balance for a player, you would use your own implementation
     */
    public static class BankAccount {
        private final UUID owner;
        private double balance;

        public BankAccount(UUID owner) {
            this.owner = owner;
            this.balance = 0.0;
        }

        public BankAccount(UUID owner, Double balance) {
            this.owner = owner;
            this.balance = balance;
        }


        public UUID getOwner() {
            return this.owner;
        }

        public double getBalance() {
            return balance;
        }

        public void setBalance(double balance) {
            this.balance = balance;
        }

    }

}
```

### Registering the Currency

To register the currency, In your main class, You must register the currency using the `CurrencyRegistry#register(Supplier<Currency>)` method.

Here is an example of how to register the currency:

```java
import dev.oribuin.fishing.model.economy.CurrencyRegistry;
import org.bukkit.Bukkit;
import org.bukkit.plugin.java.JavaPlugin;

public class MyPlugin extends JavaPlugin {

    @Override
    public void onEnable() {
        // Check if the Fishing plugin is enabled, not neccessary if the fishing plugin is a hard-dependency.
        if (Bukkit.getPluginManager().isPluginEnabled("Fishing")) {
            CurrencyRegistry.register(BankCurrency::new);
        }
    }
}
```

# Custom Conditions

Conditions are custom checks that can be applied to the player when they are fishing, they can be created by extending the `Condition` class and implementing the required methods.

Existing implementations of conditions can be found [here](https://github.com/Oribuin/Fishing/tree/main/src/main/java/dev/oribuin/fishing/model/condition/impl).

In this example, we will create a custom condition that checks if the player has a specified statistic

```java
import dev.oribuin.fishing.model.condition.CatchCondition;
import dev.oribuin.fishing.model.fish.Fish;
import org.bukkit.Statistic;
import org.bukkit.entity.FishHook;
import org.bukkit.entity.Player;
import org.bukkit.inventory.ItemStack;
import org.jetbrains.annotations.NotNull;
import org.spongepowered.configurate.objectmapping.meta.Comment;

public class StatisticCondition extends CatchCondition {

    @Comment("The statistic the player that needs to be met")
    private Statistic statistic = null;

    @Comment("The required number of times that statistic has been incremeneted.")
    private int amount = 1;

    /**
     * Check if the player meets the condition to catch the fish or not
     *
     * @param fish   The fish the player is trying to catch
     * @param player The player to check
     * @param rod    The fishing rod the player is using
     * @param hook   The fishhook the player is using
     *
     * @return Results in true if the player can catch the fish
     */
    @Override
    public boolean check(@NotNull Fish fish, @NotNull Player player, @NotNull ItemStack rod, @NotNull FishHook hook) {
        return player.getStatistic(statistic) >= this.amount;
    }

}
```

### Registering the Condition

To register the condition, In your main class, You must register the condition using the `ConditionRegistry#register(Supplier<Condition>)` method.

Here is an example of how to register the condition:

```java
import dev.oribuin.fishing.model.condition.ConditionRegistry;
import org.bukkit.Bukkit;
import org.bukkit.plugin.java.JavaPlugin;

public class MyPlugin extends JavaPlugin {

    @Override
    public void onEnable() {
        // Check if the Fishing plugin is enabled, not neccessary if the fishing plugin is a hard-dependency.
        if (Bukkit.getPluginManager().isPluginEnabled("Fishing")) {
            ConditionRegistry.register(StatisticCondition::new);
        }
    }
}
```