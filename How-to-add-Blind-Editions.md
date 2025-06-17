# Example Blind Edition
```
SMODS.BlindEdition {
    key = 'crazy', -- key
    blind_shader = 'foil', -- key for shader, include the mod prefix if needed, by default there is no shader
    loc_txt = {
        name = "Crazy",
        text = { "Craziness line 1", "Craziness line 2" }
    },
    weight = 0.3, -- weight of blind edition, by default is 1
    has_text = true, -- if false, this edition will not add any description to blinds it is applied to. true by default
    new_colour = G.C.RED, -- changes the background color while blinds with this edition are active, no color change by default
    special_colour = G.C.BLUE, -- changes the background 'special_colour' while blinds with this edition are active, no color change by default
    tertiary_colour = G.C.GREEN, -- changes the background 'tertiary_colour' while blinds with this edition are active, no color change by default
    contrast = 1, changes the 'contrast' of the background while blinds with this edition are active, is 1 by default. This should be a number
    
    loc_vars = function(self, blind_on_deck) -- SMODS object, [Small, Big, or Boss]
        return {1} -- what you'd expect
    end,
    collection_loc_vars = function(self, blind_on_deck) -- SMODS object, [Small, Big, or Boss]
        return {1} -- what you'd expect but in the collection
    end,
    set_blind = function(self, blind_on_deck) -- SMODS object, [Small, Big, or Boss]
        G.hand:change_size(-1) -- this happens when the blind is set, by default nothing happens
    end,
    defeat = function(self, blind_on_deck) -- SMODS object, [Small, Big, or Boss]
        G.hand:change_size(1) -- this happens when the blind is defeated, by default nothing happens
    end,
    dollars_mod = function(self, base_dollars, blind_on_deck) -- SMODS object, normal blind reward, [Small, Big, or Boss]
        return 2 * base_dollars -- this dictates how much money is rewarded for defeating blinds with this edition, by default does not modify blind reward
    end,
    blind_size_mult = function(self, base_blind_size, blind_on_deck) -- SMODS object, normal blind size, [Small, Big, or Boss]
        return base_blind_size * 4 -- this dictates how high the blind size is for blinds with this edition, by default does not modify blind size
    end,
    no_color = function(self) -- SMODS object
        return false -- dictates if this blind should NOT change the color, by default is only true if not colors are specified
    end,
    in_pool = function(self, blind_on_deck) -- SMODS object, [Small, Big, or Boss]
        return true -- dictates if this blind can be chosen to be applied to a blind, returns true always by default
    end,
    get_weight = function(self, blind_on_deck) -- SMODS object, [Small, Big, or Boss]
        return 0.3 -- determines the weight of this blind edition against other blind editions, by default returns self.weight
    end,
}
```
This example blind will have a red, green, and blue background and will give double reward money, have quadruple blind size, and remove 1 hand size while it is played.

`dollars_mod` can also be set to a number rather than a function and that amount will be added to blind rewards for blinds with this edition.

`blind_size_mult` can also be set to a number rather than a function and the blind size will be multiplied by that number fir blinds with this edition.
``