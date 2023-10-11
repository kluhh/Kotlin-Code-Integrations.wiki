v<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-0e6215bc-7fff-8c79-2d11-6b73078cb692"><div dir="ltr" style="margin-left:0pt;" align="left">

data class CountryItemDto(   @SerializedName("capital")   val capital: String? = "",   @SerializedName("code")   val code: String? = "",   @SerializedName("demonym")   val demonym: String? = "",   @SerializedName("flag")   val flag: String? = "",   @SerializedName("name")   val name: String? = "",   @SerializedName("region")   val region: String? = "")fun CountryItemDto.toCountryItem(): CountryItem {   return CountryItem(       capital = capital.orEmpty(),       code = code.orEmpty(),       flag = flag.orEmpty(),       demonym = demonym.orEmpty(),       name = name.orEmpty(),       region = region.orEmpty()   )}
--


</div></b>