:toc:

This page shows some ReaLearn main and controller presets that are not related to particular controllers. Feel free to add your own!

== Controller presets

=== Notes to numbers

This preset exposes each note on a MIDI keyboard as a numbered virtual control elements. Each controller mapping is named like the corresponding note (for example "C#2"). That makes it easier to identify in the main compartment which note triggers which action.

You can use this preset whenever you want to map MIDI keyboard notes to targets of your choice.

[source,lua]
----
local mappings = {}

local note_names = {
    "C",
    "C#",
    "D",
    "D#",
    "E",
    "F",
    "F#",
    "G",
    "G#",
    "A",
    "A#",
    "B",
}

for i = 0, 127 do
    local note = {
        name = note_names[i % 12 + 1] .. math.floor(i / 12),
        feedback_enabled = false,
        source = {
            kind = "MidiNoteVelocity",
            key_number = i,
        },
        target = {
            kind = "Virtual",
            character = "Multi",
            id = i
        },
    }
    table.insert(mappings, note)
end

return {
    kind = "ControllerCompartment",
    value = {
        mappings = mappings,
    },
}
----