> **Legacy OreSpawn 3 documentation for Minecraft 1.10/1.12.**
> [Open the OS3 documentation index](OreSpawn-3-Legacy-Documentation) or
> [go to the current OreSpawn 4 documentation](OreSpawn-4).

Create a class like:

	public class BaseMetalsOreSpawn implements Function<OreSpawnAPI, SpawnLogic> {
		@Override
		public SpawnLogic apply(OreSpawnAPI api) {
		SpawnLogic logic = api.createSpawnLogic();

			logic.getDimension(OreSpawnAPI.DIMENSION_WILDCARD)
 				.addOre(Blocks.COAL_ORE.getDefaultState(), 25, 12, 20, 0, 128)
			return logic;
		}
	}

then put something like:

	`FMLInterModComms.sendFunctionMessage("orespawn", "api", "mmd.orespawn.BaseMetalsOreSpawn"); `

in your `FMLPreInitializationEvent`

The class name and location is the third argument to the IMC call.
