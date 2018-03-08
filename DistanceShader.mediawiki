#summary Implementacja filtru z odległością euklidesową.


{{{
class DistanceShader
{
	public:
		DistanceShader(int _color,float fallout = 1);
	protected:
		enum
		{
			backbuf = 1,
			 dir = 0xF
		};
		struct TArgument
		{
			TArgument();
			float maxa; 
			float dy;
			float dx;
		};
		typedef Scanliner<DistanceShader> TShaderProcesor;
		friend class Scanliner<DistanceShader>;
		friend class ShaderEngine;
		inline float getAlpha(float x, float y);
		inline void eachpixel(TArgument *arg, int in, int &out);
	private:
		float delta;
		unsigned int color;
};
}}}