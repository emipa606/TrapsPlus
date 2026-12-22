# GitHub Copilot Instructions for Traps Plus (Continued) Mod

## Mod Overview and Purpose

Traps Plus (Continued) is an update to the original Traps mod, adding more variety and quality to traps in the RimWorld universe. The mod introduces several new trap types and enhances the existing ones with better textures and features.

## Key Features and Systems

### Traps

- **Bear Trap (Rearmable)**: A trap that can be reactivated after use.
- **Spikes**: A basic trap that causes damage on contact.
- **Caltrops**: A trap that deals damage to pawns and can be set in groups.
- **Body Crusher (Rearmable)**: A powerful trap that crushes the body of a pawn.
- **Body Slicer (Rearmable)**: A trap that slices the body of a pawn.
- **Heat Pad (Powered)**: A powered trap that burns pawns.
- **Freeze Pad (Powered)**: A powered trap that freezes pawns.
- **Saws (Powered)**: A powered trap that cuts through pawns.

### Texture Options

Users can choose between new and old textures for traps by rotating the trap before placing it.

## Coding Patterns and Conventions

### C# Files

- **Naming Conventions**: Class and method names follow PascalCase.
- **Documentation**: All public methods and classes should be documented with XML comments.
- **Error Handling**: Proper error handling is implemented to ensure mod stability.

### XML Files

- **Structure**: XML files follow the RimWorld XML structure and conventions.
- **Namespace**: Ensure all XML files include the correct namespace.

## XML Integration

### BetaTraps.xml

This XML file integrates with the Dorely.BetaTraps mod to add new traps to the game.

xml
<Defs>
  <Def type="ThingDef">
    <defName>BearTrap</defName>
    <label>Bear Trap</label>
    <description>A trap that can be reactivated after use.</description>
    <category>Trap</category>
    <thingClass>Building_BearTrap</thingClass>
  </Def>
  <!-- Other trap definitions -->
</Defs>


### Hediffs_Trap.xml

This XML file defines new hediffs for traps.

xml
<Defs>
  <Def type="HediffDef">
    <defName>TrapDamage</defName>
    <label>Trap Damage</label>
    <description>Damage caused by a trap.</description>
    <stages>
      <HediffStage>
        <label>Light</label>
        <severity>0.25</severity>
      </HediffStage>
      <!-- Other stages -->
    </stages>
  </Def>
  <!-- Other hediff definitions -->
</Defs>


### Buildings_Security.xml

This XML file defines new building definitions for traps.

xml
<Defs>
  <Def type="ThingDef">
    <defName>BodyCrusherTrap</defName>
    <label>Body Crusher Trap</label>
    <description>A powerful trap that crushes the body of a pawn.</description>
    <category>Trap</category>
    <thingClass>Building_BodyCrusherTrap</thingClass>
  </Def>
  <!-- Other building definitions -->
</Defs>


## Harmony Patching

Harmony patches are used to modify existing RimWorld game code without altering the original files.

### Example Patch

csharp
using HarmonyLib;
using RimWorld;
using Verse;

[HarmonyPatch(typeof(Building_BearTrap), "SpringSub")]
public class Patch_Building_BearTrap_SpringSub
{
    [HarmonyPostfix]
    public static void Postfix(Building_BearTrap __instance, Pawn victim)
    {
        // Custom code to modify the behavior of the bear trap
    }
}


## Suggestions for Copilot

1. **Texture Development**: Help in creating high-quality textures for new traps.
2. **XML Definitions**: Assist in writing and maintaining XML definitions for new traps and hediffs.
3. **C# Code**: Help in developing new trap types and modifying existing ones.
4. **Harmony Patches**: Assist in creating and maintaining harmony patches to extend or modify game behavior.
5. **Error Handling**: Provide guidance on implementing robust error handling in the mod.
6. **Documentation**: Help in writing clear and concise documentation for new features and changes.

By following these guidelines, you can contribute effectively to the Traps Plus (Continued) mod and enhance the gaming experience for RimWorld players.

## Project Solution Guidelines
- Relevant mod XML files are included as Solution Items under the solution folder named XML, these can be read and modified from within the solution.
- Use these in-solution XML files as the primary files for reference and modification.
- The `.github/copilot-instructions.md` file is included in the solution under the `.github` solution folder, so it should be read/modified from within the solution instead of using paths outside the solution. Update this file once only, as it and the parent-path solution reference point to the same file in this workspace.
- When making functional changes in this mod, ensure the documented features stay in sync with implementation; use the in-solution `.github` copy as the primary file.
- In the solution is also a project called Assembly-CSharp, containing a read-only version of the decompiled game source, for reference and debugging purposes.
- For any new documentation, update this copilot-instructions.md file rather than creating separate documentation files.


## Temporary files

- Do not create temporary files, build output, test artifacts, or Copilot session
  folders inside the mod root.
- Store temporary artifacts under `%USERPROFILE%\CopilotTemp\[modname]`.
- Direct build and test output there as well, without changing project settings.
- Clean up task-specific temporary artifacts when finished.

## Hard rules (must follow)
- Do NOT run commands that modify the repo (no git commit, git apply, dotnet format) unless explicitly asked.
- Prefer minimal reads: read only the smallest code region needed (around the suspicious lines).
- Use SonarQubeMCP to query SonarQube issues and quality gates for this project before addressing SonarQube findings.
- Use RimworldMCP to inspect RimWorld logs, exceptions, loaded mods, and game definitions when relevant.
- Use ModIssuesMCP's `get_mod_issues` tool to retrieve this mod's Trello issues when requested. Pass the absolute mod root containing `About\About.xml` as `mod_path`, not the `Source` folder; if unsure, ask the user. Check the freshness metadata; cached issues may not be current.
- MCP tools may require enabling or approval in Visual Studio. Report unavailable tools or errors rather than guessing results.

