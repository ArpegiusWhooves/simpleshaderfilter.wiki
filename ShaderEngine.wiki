#summary Kontener na filtry.

{{{
class ShaderEngine
{
	public:
		typedef std::vector<ShaderProcesor*> TProcesors;

		template<typename TShader> ShaderEngine(const TShader& shader);

		template<typename TShader> ShaderEngine& operator+= (const TShader& shader);

		~ShaderEngine();

		boost::shared_ptr<BITMAP> operator()(boost::shared_ptr<BITMAP> inbitmap, boost::shared_ptr<BITMAP>& outbitmap) const;

	private:
		TProcesors procesors;
}
}}}